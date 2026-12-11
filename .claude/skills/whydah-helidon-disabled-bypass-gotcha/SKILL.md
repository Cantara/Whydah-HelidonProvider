---
name: whydah-helidon-disabled-bypass-gotcha
description: Explains that `whydah_enabled=false` (or the property simply being absent) makes WhydahProvider.syncAuthenticate() return AuthenticationResponse.success() with hardcoded stub Subjects for every request, not a deny — a silent full authentication bypass. Use when debugging "auth not working" / "endpoint accepts anything" / "roles not being enforced" in a Helidon app using Whydah-HelidonProvider, or when a dev wants to "disable whydah locally" and needs to know what that actually does.
---

# Whydah-HelidonProvider: disabled mode is a bypass, not a lockout

`WhydahProvider` has two states, controlled by the `whydah_enabled` config key read in its
constructor (`src/main/java/net/whydah/sso/helidon/WhydahProvider.java:62`). People reach for
this flag expecting "auth off = requests rejected" or "auth off = nothing works until I wire up
real credentials." It's the opposite: **disabled = every request authenticates successfully as
a canned stub identity.**

## The actual code path

In `syncAuthenticate()` (`WhydahProvider.java:90-98`):

```java
if (!whydahEnabled) {
    log.warn("Authentication and authorization is disabled.");
    disabledAuthenticationRequests.mark();
    Subject stubUser = buildSubject(buildStubUser());
    Subject stubService = buildSubject(buildStubService());
    return AuthenticationResponse.success(stubUser, stubService);
}
```

This check runs *before* the Authorization header is even inspected. No token, malformed
token, expired token, wrong token — doesn't matter. The method returns `success()`, not
`failed()` or `abstain()`.

The stub identities come from `TestStubs.java`
(`src/main/java/net/whydah/sso/helidon/internal/TestStubs.java`):

- `buildStubUser()` → principal `"stubUser"`, role `"stub_user"`
- `buildStubService()` → principal `"stubService"`, role `"stub_service"`

Both are granted together on every disabled-mode request, as both a user Subject and a service
Subject.

## Why this matters for RBAC, not just authentication

`@Authenticated`-only endpoints (e.g. identity checks with no role constraint) are fully open
in this mode — any caller is "logged in" as `stubUser`/`stubService`.

Endpoints using `@RoleValidator.Roles(...)` are only bypassed if they happen to accept
`stub_user` / `stub_service`. This isn't hypothetical: `README.md` itself documents the pattern of
adding a role check that explicitly allows the stub role for testing —
`@RoleValidator.Roles(value = "stub_service", subjectType = SubjectType.SERVICE) //Used for testing`
on a resource that otherwise also lists `@RoleValidator.Roles(value = "service_verified", ...)`.
If that "testing" annotation (or an equivalent role grant) ships to an environment where
`whydah_enabled` ends up false, it becomes a live bypass for that endpoint, not a test-only path.

## The dangerous default: unset, not just `false`, disables auth

`whydah_enabled` is read via `getConfigValue("whydah_enabled")` →
`Boolean.parseBoolean(whydahEnabledValue)` (`WhydahProvider.java:62-63`).
`Boolean.parseBoolean(null)` is `false`. So a missing property — no `microprofile-config.properties`
on the classpath, key typo'd, wrong profile deployed, config file not copied into an image — fails
**open** into stub-auth mode, logged only as a `log.warn` / `System.out.println`, not a startup
failure. There's no fail-fast check that refuses to start, or that at least throws, when the flag
is absent in a non-test context.

Contrast with the *enabled* path: if `whydah_enabled=true` but the app can't log on to Whydah,
the constructor throws `RuntimeException` and the app won't start (`WhydahProvider.java:76-82`).
There is no equivalent safety net on the disabled side — it's silent and it starts fine.

## No test guards this

`src/test/java/net/whydah/sso/helidon/WhydahProviderTest.java` is the only test referencing
`WhydahProvider`, and its single test method (`testIsWhydahEnabled`) is empty and `@Disabled`.
`src/test/resources/META-INF/microprofile-config.properties` sets `whydah_enabled=false` for the
test run, but nothing actually asserts what `syncAuthenticate()` returns in that state — the
stub-bypass behavior is currently unverified by any passing test.

## When you hit this

- "Auth isn't rejecting bad tokens locally" / "every request seems to work no matter what I
  send" → check `whydah_enabled` first, including whether the config file is even on the
  classpath (`ConfigUtils.dynamicConfig()` silently skips sources that aren't found — see
  `ConfigUtils.java:62-80`).
- "I just want to disable Whydah locally" → understand you're not turning auth off, you're
  switching every caller to `stubUser`/`stub_service`. If the endpoint's role check accepts
  those roles, access is unconditionally granted.
- Before deploying with `whydah_enabled=false` (or relying on it being unset) anywhere other than
  a local/test box, confirm no production role check lists `stub_user`/`stub_service`.
