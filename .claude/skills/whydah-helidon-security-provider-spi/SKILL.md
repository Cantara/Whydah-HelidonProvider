---
name: whydah-helidon-security-provider-spi
description: Explains how WhydahProvider (net.whydah.sso.helidon.WhydahProvider) plugs into Helidon's SynchronousProvider/AuthenticationProvider SPI through syncAuthenticate(), and which AuthenticationResponse state (success/successService/failed/abstain) each code path actually returns. Use when tracing what a given Authorization header produces, adding a new auth outcome to syncAuthenticate(), or figuring out why a request got failed/abstain/successService instead of the expected response.
---

# WhydahProvider's Helidon Security SPI contract

`WhydahProvider` (`src/main/java/net/whydah/sso/helidon/WhydahProvider.java`) is a Helidon SE/MP
security provider: it `extends SynchronousProvider implements AuthenticationProvider`
(`io.helidon.security.spi.SynchronousProvider`, `io.helidon.security.spi.AuthenticationProvider`,
Helidon `2.6.14` per `pom.xml`). It's registered purely through config, not code — there is no
`Security.builder().addProvider(...)` call anywhere in this repo. Wiring is done in the consuming
app's `application.yaml`:

```yaml
security:
  providers:
    - atn:
      class: "net.whydah.sso.helidon.WhydahProvider"
```

`SynchronousProvider` is what turns the async SPI method Helidon actually calls into the single
method this class implements:

```java
@Override
protected AuthenticationResponse syncAuthenticate(ProviderRequest providerRequest)
```

Everything below is about what happens inside that one method.

## The four branches, and what they actually return

Reading top to bottom (`WhydahProvider.java:90-123`):

1. **`!whydahEnabled`** → `AuthenticationResponse.success(stubUser, stubService)` using
   `TestStubs.buildStubUser()`/`buildStubService()`. This is the "disabled" bypass path — covered
   by a separate skill, not repeated here.
2. **No `Authorization` header** (`providerRequest.env().headers().containsKey("Authorization")`
   is false) → `anonymousAuthenticationFailed.mark()`, then
   `AuthenticationResponse.failed("Missing Authorization Bearer Token.")`.
3. **Header present, token invalid/unknown** → `whydahIntegration.findServiceAuth(clientTokenId)`
   (`WhydahApplicationClient.findServiceAuth`, which round-trips to the STS via
   `CommandGetApplicationIdFromApplicationTokenId`) returns `null` →
   `applicationAuthenticationFailed.mark()`, then
   `AuthenticationResponse.failed("ClientTokenId: " + clientTokenId + " is not authenticated or authorized.")`.
4. **Header present, token resolves** → `findServiceAuth` returns a non-null `Authentication`,
   wrapped into a `Subject` via `buildSubject(...)`, `applicationAuthenticationOk.mark()`, then
   **`AuthenticationResponse.successService(service)`** — not `success(user, service)`. Only the
   service subject is ever populated; there is no user subject anywhere in this method. That
   matches the README ("What will be implemented later" lists User-TokenId / JWT-user validation
   as not-yet-built) — this provider currently only authenticates *applications/services*, never
   end users, despite `userAuthenticationOk`/`userAuthenticationFailed` meters being declared in
   the constructor. Those two meters are never `.mark()`ed anywhere in `syncAuthenticate()`.

### `abstain()` is reachable in source but dead in practice

There's a nested `if (whydahEnabled) {...} else { ... return AuthenticationResponse.abstain(); }`
guarding branch 3/4 (`WhydahProvider.java:108-122`). But the method's first line already returned
early when `!whydahEnabled`, and nothing between that check and this one can change the field. So
by the time execution reaches the nested `if`, `whydahEnabled` is always `true` — the `else` that
returns `abstain()` is unreachable dead code. If you're trying to find where this provider
abstains (vs. fails) on a token lookup, it doesn't currently exist as a live path.

### The commented-out annotation-driven branch

Lines 124-151 are a large commented-out block that would walk
`providerRequest.endpointConfig().securityLevels()` and build a response from `@Authentication`
annotations on the matched endpoint (`SecurityLevel.filterAnnotations(Authentications.class, ...)`).
This is dead/never-compiled code, not a fallback — `supportedAnnotations()` (below) advertises
annotation support that `syncAuthenticate()` itself never consumes at runtime.

## `supportedAnnotations()` is declared but unused at runtime

```java
@Override
public Collection<Class<? extends Annotation>> supportedAnnotations() {
    return Set.of(Authentication.class);
}
```

This tells Helidon's security layer that `@Authentication`/`@Authentications` annotations on a
secured method are meaningful to this provider. In the current, live `syncAuthenticate()` body,
that's **not actually true** — the method never calls `providerRequest.endpointConfig()` at all;
the only place that logic exists is the commented-out block above. Don't assume per-method
`@Authentication(...)` metadata influences the live auth decision — it doesn't, today. (How a
*consumer* resource declares `@Authenticated` / `RoleValidator.Roles` to require auth is a
different, authorization-side concern covered elsewhere — not this skill.)

## `buildSubject`: `Authentication` is overloaded as both annotation and plain DTO

`net.whydah.sso.helidon.Authentication` is declared as a Java annotation (`@Retention(RUNTIME)`,
`@Target(METHOD)`, `@Repeatable(Authentications.class)`) with `value()`, `type()`, `roles()`,
`scopes()`. `WhydahProvider.buildSubject(Authentication authentication)` reads those same
accessors to build a Helidon `Subject`:

```java
subjectBuilder.principal(Principal.create(authentication.value()));
for (String role : authentication.roles())   subjectBuilder.addGrant(Role.create(role));
for (String scope : authentication.scopes()) subjectBuilder.addGrant(Grant.builder().name(scope).type("scope").build());
```

The instance `buildSubject` receives from the live `successService` path is **not** a real
annotation obtained via reflection — `WhydahApplicationClient.findServiceAuth` (`internal/WhydahApplicationClient.java:28-64`)
hand-builds an anonymous `new Authentication() { ... }` implementing just those four methods, as a
quick value carrier. It skips `annotationType()`'s real contract and annotation `equals()`/
`hashCode()` semantics — fine for `buildSubject`'s narrow use, but don't reuse this object anywhere
that expects genuine `java.lang.annotation.Annotation` equality/identity behavior. Its `type()`
is hardcoded to `SubjectType.SERVICE`, `roles()` to `{"service_verified"}` (or empty if
`applicationId` is blank), and `scopes()` to the hardcoded pair `{"tfm2rec_read", "tfm2rec_write"}`
— these scope strings look application-specific, not generic defaults; check before assuming
they're safe to reuse outside the original use case.

## Token parsing gotcha

`clientTokenId = bearerToken.substring(7)` (`WhydahProvider.java:107`) blindly strips 7 characters
— it does not check the header actually starts with the literal `"Bearer "` (case-sensitive, no
`startsWith` guard). A header present but not shaped like `Bearer <token>` still gets sliced and
sent to the STS lookup rather than rejected up front as malformed.

## No automated coverage

`src/test/java/net/whydah/sso/helidon/WhydahProviderTest.java` has exactly one test method,
`@Disabled`. Behavior above was read directly from `syncAuthenticate()`'s source, not confirmed by
any passing test.
