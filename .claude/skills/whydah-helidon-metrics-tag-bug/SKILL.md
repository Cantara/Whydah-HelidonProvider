---
name: whydah-helidon-metrics-tag-bug
description: Documents a copy-paste bug in WhydahProvider's constructor where the user-authentication Meters are registered with the same "client=application" tag as the application-authentication Meters, instead of "client=user". Use this when adding, wiring up, or debugging the `whydah-authentication` metric's Meters in WhydahProvider, or when a dashboard/alert built on its `client` tag dimension looks wrong (user vs. application counts don't add up, or user auth appears to never fire while application auth looks inflated).
---

# WhydahProvider metrics: user-auth Meters silently alias application-auth Meters

## The bug

In `src/main/java/net/whydah/sso/helidon/WhydahProvider.java`, the constructor registers six
`Meter`s against one metric name, `WHYDAH_AUTHENTICATION = "whydah-authentication"`, distinguished
only by MicroProfile Metrics tags:

```java
applicationAuthenticationOk     = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("client", "application"), new Tag("ok", "count"));
applicationAuthenticationFailed = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("client", "application"), new Tag("failed", "count"));
userAuthenticationOk            = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("client", "application"), new Tag("ok", "count"));   // BUG: should be "user"
userAuthenticationFailed        = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("client", "application"), new Tag("failed", "count")); // BUG: should be "user"
anonymousAuthenticationFailed   = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("client", "anonymous"),   new Tag("failed", "count"));
disabledAuthenticationRequests  = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("disabled", "count"));
```

`userAuthenticationOk` and `userAuthenticationFailed` were copy-pasted from the
`applicationAuthenticationOk`/`applicationAuthenticationFailed` lines above them and the
`Tag("client", "application")` was never changed to `Tag("client", "user")`.

This is a copy-paste bug, not a config or auth-logic issue — it has nothing to do with
`whydah_enabled`, the disabled-bypass path, or config resolution order (see the other two
local skills for those).

## Why it's worse than "wrong label"

MicroProfile Metrics / Helidon's registry keys a metric by **name + full tag set**. Because
`userAuthenticationOk`'s name+tags (`whydah-authentication{client=application,ok=count}`) are
*identical* to `applicationAuthenticationOk`'s, `metricRegistry.meter(...)` returns the **same
underlying `Meter` instance** for both fields. They are not two meters with the same label by
coincidence — they are one meter referenced by two differently-named Java fields. The same is
true for `userAuthenticationFailed` / `applicationAuthenticationFailed`.

Practically: any `.mark()` call made against `userAuthenticationOk` or `userAuthenticationFailed`
in the future would increment the exact same counter as the application-auth path, not a
separate one — and a dashboard/alert sliced on `client=user` vs `client=application` for the
`whydah-authentication` metric is reading corrupted data (the "user" series simply doesn't exist
as a distinct time series; what you see on `client=application` already includes any user marks).

## Current status: latent, not (yet) actively corrupting

As of this reading of `syncAuthenticate(...)`, only these meters are ever `.mark()`'d:
- `disabledAuthenticationRequests` (when `!whydahEnabled`, and again in the dead `disabledAuthenticationRequests.mark()` branch after the final `else` — see the `whydah-helidon-disabled-bypass-gotcha` skill for that unrelated path)
- `anonymousAuthenticationFailed` (missing `Authorization` header)
- `applicationAuthenticationOk` / `applicationAuthenticationFailed` (the `findServiceAuth` branch)

`userAuthenticationOk` and `userAuthenticationFailed` are registered but **never marked anywhere
in this class**. There is no class-level comment on `WhydahProvider` saying so — the evidence is
the README's "What will be imlpemented later" section (JWT/UserToken validation listed as
not-yet-built) plus the large commented-out block at the bottom of `syncAuthenticate` (lines
~124-151, iterating `SecurityLevel`/`Authentication` annotations for a `SubjectType.USER` path),
which together confirm user-token authentication was planned but isn't wired up in this version.

**Implication for whoever adds that user-auth path later:** the moment someone starts calling
`userAuthenticationOk.mark()` / `userAuthenticationFailed.mark()` from new code, those marks will
land on the `client=application` series, not a new `client=user` series — silently inflating the
application counts and leaving `client=user` permanently at zero. This will look like "user auth
never happens" in any dashboard that filters on the tag, even though it's firing.

## Fix

Change the two `userAuthentication*` registrations to tag `client` as `"user"`:

```java
userAuthenticationOk     = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("client", "user"), new Tag("ok", "count"));
userAuthenticationFailed = metricRegistry.meter(WHYDAH_AUTHENTICATION, new Tag("client", "user"), new Tag("failed", "count"));
```

## When to flag this

- Someone is wiring up the commented-out user-token authentication path and will need to call
  `userAuthenticationOk`/`userAuthenticationFailed` — flag the tag bug *before* they ship marks
  against it, not after.
- Someone is building/debugging a dashboard or alert on the `whydah-authentication` metric's
  `client` dimension and the `user` series is empty or the numbers don't reconcile.
- Any future refactor of the metrics block in `WhydahProvider`'s constructor — fix this in the
  same pass rather than copy-pasting the stale tags forward again.

This bug predates this skill: it was introduced in commit `638ae80` ("Adding metrics and
disabling access when unauthenticated") and is still present on `origin/main` as of 2026-12-11.
