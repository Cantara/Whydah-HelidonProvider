# Whydah-HelidonProvider

## What this is

A Helidon `SecurityProvider` **library** (JAR) — `net.whydah.sso:Whydah-HelidonProvider` —
not a standalone service. It has no `main()`. A downstream Helidon-MP application consumes it
via a `pom.xml` dependency plus a `security-provider` registration in its own
`application.yaml` (and `META-INF/microprofile-config.properties` for config). See
`.claude/skills/whydah-helidon-build-and-dependency-pattern/SKILL.md` for the exact three-file
wiring a consumer needs.

## Scope reality: service auth only, user auth is roadmap

Only application/service-level authentication is implemented today: validating an
`ApplicationTokenId` presented as a Bearer token against the Whydah SecurityTokenService.
**User-level JWT/UserToken authentication is NOT implemented.** The README's "what will be
implemented later" section describing it is a roadmap note, not a bug report — don't treat its
absence as something broken, and don't assume partial code exists to extend. See
`.claude/skills/whydah-helidon-service-only-auth-scope/SKILL.md`.

## SAFETY-CRITICAL: `whydah_enabled=false` is a full auth bypass, not a lockout

When the config key `whydah_enabled` is `false` — **or simply absent/unset**, since
`Boolean.parseBoolean(null)` is `false` — `WhydahProvider.syncAuthenticate()` returns
`AuthenticationResponse.success()` with hardcoded **stub** user and service `Subject`s for
*every* request, before the Authorization header is even inspected. No token, a malformed
token, an expired token — none of it matters in this mode. This fails open silently (a
`log.warn`, not a startup failure). Never toggle this (or let it end up unset) anywhere but
local/dev without understanding the blast radius — especially if a resource's role check
accepts the stub roles (`stub_user` / `stub_service`), which happens to be a pattern the
README itself demonstrates. See
`.claude/skills/whydah-helidon-disabled-bypass-gotcha/SKILL.md`.

## Build/version facts

- Helidon **2.6.14** — Helidon 2 / MicroProfile-style, **not** Helidon 4 SE/reactive. A major
  Helidon bump is a breaking rewrite here, not a routine dependency update (Renovate has a
  standing rule disabling major-version PRs for `io.helidon*`).
- JDK **11** target.
- Parent POM: `no.cantara.emi:parent:8` (Cantara parent, not in this repo).
- Building or consuming this artifact requires the Cantara release and snapshot Maven repos
  (`cantara-releases`, `cantara-snapshots` in `pom.xml`) to resolve the parent POM and the
  `Whydah-Java-SDK` dependency.

## Ecosystem pointers

This library calls into `Whydah-Java-SDK`
(`WhydahApplicationSession`, `CommandGetApplicationIdFromApplicationTokenId` via Hystrix), which
talks to `Whydah-SecurityTokenService`. Rather than re-explaining that here, use the existing
skills that cover it:

- `cantara-whydah` — ecosystem map
- `whydah-sdk-development` — SDK/Hystrix details
- `whydah-sts-development` — STS server side

## Test coverage honesty

`WhydahProviderTest` is an empty, `@Disabled` stub — do not assume `syncAuthenticate()` or metrics
have any test coverage; none of that is actually exercised. The only real unit test of
`WhydahProvider`/`WhydahApplicationClient` business logic is `WhydahApplicationClientTest`, and it
covers only `findServiceAuth()`. (`ConfigUtils.dynamicConfig()`'s precedence *is* covered, by
`ConfigUtilsTest` — see `.claude/skills/whydah-helidon-config-resolution-order/SKILL.md`.) See
`.claude/skills/whydah-helidon-testing-patterns/SKILL.md` before adding a test — it also explains
the one mock seam that exists (and the one that's missing on `WhydahProvider`).

## Known doc/manifest drift (as of 2026-12-11) — don't trust these blindly

- `knowledge.yaml`'s `version` (`0.4.1-SNAPSHOT`) lags `pom.xml`'s actual version
  (`0.4.41-SNAPSHOT`).
- `llms.txt` points at a KCP v0.14 manifest hosted on the Cantara wiki, while `knowledge.yaml`
  itself declares `kcp_version: "0.26"` and is hosted on GitHub raw. These two don't agree and
  should be reconciled in a later phase — don't treat either as settled fact in the meantime.

## Local-checkout freshness warning

This repo's local checkout(s) have been observed stale by months versus `origin/main`. Always
verify against origin before trusting local `HEAD` for anything beyond casual reading.

## Skills

`.claude/skills/` holds 8 topic-specific skills covering the provider's SPI integration, config
resolution order, the disabled-mode bypass, a metrics tagging bug, resource-level authorization
patterns, the service-only auth scope, testing seams, and the build/dependency pattern. Each
`SKILL.md`'s frontmatter `description` says exactly when to use it — check there before doing
related work rather than duplicating that detail here.
