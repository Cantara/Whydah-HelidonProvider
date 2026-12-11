---
name: whydah-helidon-service-only-auth-scope
description: Explains that Whydah-HelidonProvider currently authenticates only ApplicationTokenId/service callers (the README's user/JWT auth is an unbuilt roadmap item) and that WhydahApplicationClient.findServiceAuth() hardcodes consumer-specific scopes. Use when asked to add user/JWT authentication to this provider, when reviewing or extending findServiceAuth()'s roles/scopes, or when deciding whether a change here is "generic library" work versus a client-specific hack.
---

# Whydah-HelidonProvider: service-only today, scopes are hardcoded

This SPI module only does one kind of authentication end to end: a service
presenting an `ApplicationTokenId` as a Bearer token. Everything else the
README describes is unbuilt. Don't assume user auth exists just because the
annotation and resource-layer code have a `USER` case.

## What's actually implemented

`WhydahProvider.syncAuthenticate()`
(`src/main/java/net/whydah/sso/helidon/WhydahProvider.java:90`) does exactly
one real path:

1. Read the `Authorization` header, strip the first 7 chars (`"Bearer "`) to
   get `clientTokenId` (line 107).
2. Call `whydahIntegration.findServiceAuth(clientTokenId)`
   (`WhydahApplicationClient.java:28`), which resolves an `applicationId` via
   `CommandGetApplicationIdFromApplicationTokenId` and, if found, returns an
   `Authentication` with `type() == SubjectType.SERVICE`.
3. On success: `AuthenticationResponse.successService(service)` — note
   **`successService`**, not `success(user, service)`. There is no user
   `Subject` built on this path at all.

There is no code path anywhere in this module that validates a user token,
a JWT, or `Whydah-User-TokenId`. The only "user" subject that ever exists is
the disabled-mode stub (`buildStubUser()` in `TestStubs.java`, used only when
`whydah_enabled=false`, see `WhydahProvider.java:91-98`).

## The README roadmap is not done — treat it as a backlog, not docs

`README.md` lines 7–15 ("What will be imlpemented later") list, as not yet
built:
- `Whydah-App-TokenId` / `Whydah-User-TokenId` header-based validation
- `Authorization AppTokenId ...` / `Authorization UserTokenId ...` schemes
- Bearer JWT representing the user *and* service
- "Validating User based on JWT and UserToken from SecurityTokenService"

If a task asks you to "add user login support" or "validate the JWT", there
is no existing partial implementation to extend — `WhydahApplicationClient`
has no `findUserAuth()` method, and `WhydahProvider` has no branch that would
call one. This is greenfield work inside an otherwise-service-only provider,
not a bug fix.

Also worth knowing before touching this: the commented-out
`@Authentication(value = "user", ...)` annotations on
`WhydahServicesAuthResource.adminResource()`
(`src/main/java/net/whydah/sso/helidon/WhydahServicesAuthResource.java:23-29`)
are dead/aspirational — they reference a resource-level declarative auth
style that `WhydahProvider` doesn't act on (the provider never inspects
`@Authentication` annotations on the endpoint; that logic is itself
commented out in `WhydahProvider.syncAuthenticate()`, lines 124-151). Don't
treat live-looking comments like these as evidence of a working feature.

## `findServiceAuth()` hardcodes client-specific scopes

`WhydahApplicationClient.java:58-60`:

```java
@Override
public String[] scopes() {
    return new String[]{"tfm2rec_read", "tfm2rec_write"};
}
```

Every successfully authenticated service — regardless of which
`applicationId` it resolved to — gets granted exactly these two scopes,
unconditionally. `tfm2rec_read`/`tfm2rec_write` read as a specific consuming
application's permission names (likely one particular Whydah-integrated
client), not a generic default. Contrast this with:

- `TestStubs.buildStubService()` / `buildStubUser()`
  (`internal/TestStubs.java:29`, `:59`), which both return `new String[0]` —
  the stub/disabled path grants **no** scopes.
- `WhydahApplicationClientTest.findServiceAuthValid()`
  (`src/test/java/net/whydah/sso/helidon/internal/WhydahApplicationClientTest.java`),
  which asserts `value()`, `roles()`, and `type()` but never asserts on
  `scopes()` — the hardcoded scope list isn't even pinned by a test, so
  nothing breaks (or warns you) if you change or remove it.

Downstream, these scopes are granted as `Grant` objects with
`type("scope")` in `WhydahProvider.buildSubject()`
(`WhydahProvider.java:161-166`), but **nothing in this repo currently reads
or enforces scope grants** — `WhydahServicesAuthResource` only guards its
endpoint with `@RoleValidator.Roles(value = "service_verified", ...)`
(role-based), not a scope check. So today the hardcoded scopes are plumbed
all the way through to the `Subject` but are dead weight from this
library's own resource's point of view.

## What this means in practice

- If you're asked to make this provider reusable across Whydah consumers
  (not just the one `tfm2rec_*` client it currently assumes), the fix point
  is `WhydahApplicationClient.findServiceAuth()` line 59 — scopes need to
  come from somewhere per-application (config, a Whydah lookup, the
  `applicationId` itself) rather than being a literal array.
- If you're asked to add user authentication, there is no partial
  `findUserAuth()` to patch — you're adding a new method on
  `WhydahApplicationClient`, a new branch in `WhydahProvider.syncAuthenticate()`
  that builds a real user `Subject` (today only `successService(...)` is
  ever returned on the real path), and very likely a new SecurityTokenService
  command alongside `CommandGetApplicationIdFromApplicationTokenId`.
- Don't cite the README's "What is implemented" section as if the roadmap
  section below it describes current behavior — they're deliberately split
  into done vs. not-done, and only the first is true.
