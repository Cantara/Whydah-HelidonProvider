---
name: whydah-helidon-build-and-dependency-pattern
description: Covers the Maven coordinates, parent POM, Cantara release/snapshot repositories, and Helidon/JDK version pins needed to build, release, or consume net.whydah.sso:Whydah-HelidonProvider, plus the pom.xml/application.yaml/microprofile-config.properties wiring a downstream Helidon app needs to add this security provider. Use when adding this library as a dependency in another project, debugging a failed dependency or parent-POM resolution, deciding whether a Helidon-version bump is safe, or walking through this repo's release history.
---

# Whydah-HelidonProvider build and dependency pattern

## Maven coordinates
- `groupId`: `net.whydah.sso`
- `artifactId`: `Whydah-HelidonProvider`
- Trunk version (`pom.xml`): `0.4.41-SNAPSHOT`
- `<scm><tag>` element: `Whydah-HelidonProvider-0.4.19` — this is stale relative to the trunk version (release history below shows releases well past `0.4.19`); don't trust `<tag>` as "the latest release".
- Parent: `no.cantara.emi:parent:8`. This parent is not in this repo — it supplies things like `distributionManagement` that aren't visible by reading this pom alone, so don't assume this repo's `pom.xml` is self-contained for release targets.

## Why the `<repositories>` block exists
`pom.xml` declares two repos, with comments stating exactly why each is there:
```xml
<!-- Needed for parent -->
<repository><id>cantara-releases</id><url>https://mvnrepo.cantara.no/content/repositories/releases/</url></repository>
<!-- Needed for SDK snapshots -->
<repository><id>cantara-snapshots</id><url>https://mvnrepo.cantara.no/content/repositories/snapshots/</url></repository>
```
`cantara-releases` is needed to resolve `no.cantara.emi:parent:8` itself. `cantara-snapshots` is needed because the `Whydah-Java-SDK` dependency (pinned via the `${whydah-java-sdk-version}` property, currently `3.1.14`) is sometimes consumed as a `-SNAPSHOT` during co-development with the SDK. A downstream project consuming `Whydah-HelidonProvider` that doesn't already inherit the same Cantara parent needs to add both repos itself, or resolution of this artifact (for the parent) and/or its SDK dependency (for snapshots) will fail against Maven Central alone.

## Helidon version: 2.x (MP), not Helidon 4
`helidon-version` = `2.6.14`. Every `io.helidon.*` dependency — `helidon-security`, `helidon-security-providers-common`, `helidon-security-annotations`, `helidon-security-abac-role`, `helidon-metrics`, plus test-scope `helidon-config-hocon` / `helidon-config-yaml` — is pinned to this one property and declared `<scope>provided</scope>`: the consuming application supplies the matching Helidon runtime, this JAR does not bundle it.

`renovate.json` has a standing rule that disables Renovate major-version PRs for `^io\.helidon` packages. Its `description` spells out why: "Helidon 4 is a breaking rewrite (SynchronousProvider, io.helidon.metrics.RegistryFactory, MP-metrics Meter/Tag are all gone). The code targets Helidon 2.x, so a major bump does not compile until it is migrated by hand." Don't accept a Helidon major bump here without that migration — it is explicitly not a routine dependency update. The `maven-javadoc-plugin` execution in `pom.xml` even carries a dangling `<!-- ... TODO helidon 4 -->` next to a commented-out `<additionalparam>-Xdoclint:none</additionalparam>`, marking a spot that will need revisiting once that migration happens.

## JDK target: 11, with a disabled module-info
`jdk.version` = `11`, used for `maven-compiler-plugin`'s `<source>`/`<target>`. `src/main/java/module-info.java.bak` is a real JPMS module descriptor —
```java
module net.whydah.sso.helidon {
    requires io.helidon.security;
    requires io.helidon.security.annotations;
    requires io.helidon.security.abac.role;
    requires java.logging;
    exports net.whydah.sso.helidon;
}
```
— but the `.bak` extension means it is not picked up by the build. The project compiles as a plain classpath JAR, not a JPMS module, even though it targets Java 11. The file also has a commented-out `requires java.xml.bind` with a note that hk2/Jersey needed it; if you ever re-activate this module descriptor (rename to `module-info.java`), re-validate it against the current dependency set first — it predates the currently pinned versions.

## Release mechanics
`git log -- pom.xml` shows the standard two-commit `maven-release-plugin` pattern repeating: `[maven-release-plugin] prepare release Whydah-HelidonProvider-X.Y.Z` immediately followed by `[maven-release-plugin] prepare for next development iteration` (which bumps trunk to the next `-SNAPSHOT`), with Renovate dependency-bump PRs (e.g. `ch.qos.logback:logback-classic`, `org.mockito:mockito-core`, `maven-surefire-plugin`) landing in between releases. There is no GitHub Actions workflow in this repo that builds/releases the JAR — the only workflow, `.github/workflows/sign-kcp.yml`, re-signs `knowledge.yaml` on push to `main`/`master` when that file changes (delegating to `Cantara/.github/.github/workflows/sign-kcp.yml@main`) and has nothing to do with publishing the artifact.

## Wiring this into a downstream Helidon MP app
Per `README.md`, three files a consuming application touches:

1. **`pom.xml`** — add the dependency. The README's own example pins `0.1.0`, which is far behind trunk (`0.4.41-SNAPSHOT`) — treat that version number as illustrative only and resolve the actual current release from the Cantara release repo, not from the README:
   ```xml
   <dependency>
     <groupId>net.whydah.sso</groupId>
     <artifactId>Whydah-HelidonProvider</artifactId>
     <version>...</version>
   </dependency>
   ```
2. **`src/main/resources/application.yaml`** — register the provider on Helidon's security SPI:
   ```yaml
   security:
     providers:
       - atn:
         class: "net.whydah.sso.helidon.WhydahProvider"
   ```
3. **`src/main/resources/META-INF/microprofile-config.properties`** — supply the keys `WhydahProvider` reads: `whydah_enabled`, `whydah_uri`, `whydah_application_name`, `whydah_application_id`, `whydah_application_secret`. (For exactly how/where these resolve across files, and the README's misleading override filename, see the `whydah-helidon-config-resolution-order` skill — this skill only covers that these three files are the wiring surface, not the resolution order between them.)

The README repeats the `application.yaml` provider-registration snippet a second time for `src/test/resources/application.yaml` — a downstream app wiring up integration tests needs the same provider registered there too, separately from `src/main`.

## Scope note
This skill covers getting the artifact *built, versioned, released, and consumed*: Maven coordinates, parent/repo resolution, Helidon/JDK pins, release-commit shape, and the three-file downstream wiring. It does not cover `WhydahProvider`'s runtime behavior once wired up — see `whydah-helidon-config-resolution-order` (config-source precedence) and `whydah-helidon-disabled-bypass-gotcha` (what `whydah_enabled=false` actually does) for that, or the repo-external `whydah-sdk-development` / `whydah-sts-development` / `whydah-core-backend` skills for the Whydah SDK and backend this library talks to.
