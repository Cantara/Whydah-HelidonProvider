---
name: whydah-helidon-testing-patterns
description: Explains the one working mock seam in Whydah-HelidonProvider — WhydahApplicationClient's package-private execute() plus its protected test-only constructor, as exercised by WhydahApplicationClientTest — and that WhydahProvider itself has no equivalent seam, so syncAuthenticate(), config loading and the Meter fields are completely untested (WhydahProviderTest is an empty @Disabled stub). Use when about to add or extend a test in this repo, not when debugging why auth behaves a certain way at runtime.
---

# Testing patterns in Whydah-HelidonProvider

This repo has exactly one real unit test for `WhydahProvider`/`WhydahApplicationClient`
business logic (`WhydahApplicationClientTest`) and one empty, disabled placeholder
(`WhydahProviderTest`). A third test file, `ConfigUtilsTest`, is real and passing too, but
it only exercises `ConfigUtils.dynamicConfig()` directly (see the
`whydah-helidon-config-resolution-order` skill) — it says nothing about `WhydahProvider` or
`WhydahApplicationClient` themselves. Before adding a test here, know which seam exists and
which doesn't.

## The one seam that exists: `WhydahApplicationClient`

`src/main/java/net/whydah/sso/helidon/internal/WhydahApplicationClient.java`
has two constructors:

```java
public WhydahApplicationClient(String securityTokenServiceUri) {
    this.securityTokenServiceUri = URI.create(securityTokenServiceUri);
    hystrixCommandRunner = new HystrixCommandRunner();
}

protected WhydahApplicationClient(URI securityTokenServiceUri, HystrixCommandRunner hystrixCommandRunner) {
    this.securityTokenServiceUri = securityTokenServiceUri;
    this.hystrixCommandRunner = hystrixCommandRunner;
}
```

The `public` one is what `WhydahProvider` actually calls in production (it
builds its own `HystrixCommandRunner`, which makes real network calls via
Hystrix commands). The `protected` one exists *only* to let a test in the same
package (`net.whydah.sso.helidon.internal`) inject a mock runner —
`WhydahApplicationClientTest` is that test, and it's the only caller of this
constructor anywhere in the codebase.

`HystrixCommandRunner.execute(HystrixCommand<String> command)`
(`src/main/java/net/whydah/sso/helidon/internal/HystrixCommandRunner.java`)
is package-private — no modifier — which is what makes it mockable with
Mockito without a mocking framework that bypasses visibility. `findServiceAuth`
and `getApplicationTokenFromTokenId` call `hystrixCommandRunner.execute(...)`
rather than `command.execute()` directly, which is the only reason the real
`CommandGetApplicationIdFromApplicationTokenId` Hystrix command (and the
network call inside it) never actually runs in the test — Mockito intercepts
at the `HystrixCommandRunner` boundary, one level above the command itself:

```java
hystrixCommandRunner = mock(HystrixCommandRunner.class);
client = new WhydahApplicationClient(URI.create("http://localhost"), hystrixCommandRunner);
when(hystrixCommandRunner.execute(any())).thenReturn("applicationId");
```

This covers `findServiceAuth`'s two branches (null/empty applicationId →
`null` Authentication; non-empty → an `Authentication` with
`SubjectType.SERVICE`, role `service_verified`, scopes
`tfm2rec_read`/`tfm2rec_write`). If you add a new method to
`WhydahApplicationClient` that goes through `hystrixCommandRunner.execute`,
this is the pattern to copy — same package, same protected constructor, same
`mock(HystrixCommandRunner.class)`.

## The seam that's missing: `WhydahProvider`

`WhydahProvider` (`src/main/java/net/whydah/sso/helidon/WhydahProvider.java`)
has **no test constructor**. Its only constructor:

- calls `RegistryFactory.getInstance().getRegistry(...)` and creates six
  `Meter` fields directly from a real `MetricRegistry`
- reads `whydah_enabled`/`whydah_uri`/`whydah_application_id`/etc. via
  `ConfigUtils.getConfigValue`
- when `whydah_enabled=true`, constructs a real `CredentialStore` and
  `WhydahApplicationClient` and calls `credentialStore.getApplicationTokenId()`,
  which attempts a live logon to Whydah and **throws `RuntimeException`** if it
  fails

There is no way to inject a mock `CredentialStore`, `WhydahApplicationClient`,
or `MetricRegistry` the way `WhydahApplicationClientTest` injects a mock
`HystrixCommandRunner`. Concretely, this means:

- You cannot construct a `WhydahProvider` in a test at all unless
  `whydah_enabled` resolves to `false` on the test classpath — which is exactly
  the case today, since `src/test/resources/META-INF/microprofile-config.properties`
  sets `whydah_enabled=false`. Flip that to `true` in a test without also
  mocking the network, and the constructor throws instead of returning an
  object to test.
- Even with `whydah_enabled=false` so the object *can* be constructed, there's
  still no seam to call `syncAuthenticate(ProviderRequest)` with a controlled
  `ProviderRequest` — `SynchronousProvider.syncAuthenticate` is `protected`,
  and `ProviderRequest`/its `SecurityEnvironment` headers map need a real or
  mocked Helidon request to exercise the `Authorization` header branches.
- `WhydahProviderTest` (`src/test/java/net/whydah/sso/helidon/WhydahProviderTest.java`)
  is the only test file referencing `WhydahProvider`, and it's a single
  `@Disabled @Test public void testIsWhydahEnabled() {}` with an empty body —
  it currently proves nothing.

## What's actually untested as a result

Because of the missing seam, none of the following has a passing test
anywhere in the repo:

- `syncAuthenticate()`'s branches: the `whydahEnabled` stub-bypass path
  (`buildStubUser()`/`buildStubService()` via `TestStubs`), the missing-header
  → `AuthenticationResponse.failed(...)` path, and the
  `whydahIntegration.findServiceAuth(clientTokenId)` success/failure paths
- `buildSubject(Authentication)` — role/scope-to-`Grant` mapping
- Metric marking: `applicationAuthenticationOk`/`Failed`,
  `anonymousAuthenticationFailed`, `disabledAuthenticationRequests` are marked
  in `syncAuthenticate()`, but `userAuthenticationOk`/`userAuthenticationFailed`
  are created in the constructor and **never marked anywhere** — if you're
  writing a metrics test, don't assume all six `Meter` fields are reachable
  from `syncAuthenticate()`; only four of them are currently wired up.
- The constructor's config-driven branch into `CredentialStore`/
  `WhydahApplicationClient` construction and the `RuntimeException` on failed
  logon

## If you need to add a test for `WhydahProvider` logic

The `WhydahApplicationClient` pattern is the template: add a package-visible
or protected constructor (or a package-private setter) that lets a test in
`net.whydah.sso.helidon` inject mocks for `CredentialStore`,
`WhydahApplicationClient`, and the `Meter` fields, then call
`syncAuthenticate` with a mocked `ProviderRequest`. Without that refactor,
anything beyond the disabled-stub path requires either reflection or
standing up real Helidon security/metrics infrastructure in the test, neither
of which this repo currently does.
