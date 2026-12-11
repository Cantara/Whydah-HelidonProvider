---
name: whydah-helidon-config-resolution-order
description: Explains Whydah-HelidonProvider's config-source precedence in ConfigUtils.dynamicConfig() (local_config.properties > application.properties > application.yaml > microprofile-config.properties) and the README's wrong filename for the local override. Use when a config value (whydah_uri, whydah_application_id/secret/name, whydah_enabled) set in one file isn't taking effect, or when "my local override isn't picked up" / "which properties file wins" comes up in this repo.
---

# Whydah-HelidonProvider config resolution order

`ConfigUtils.dynamicConfig()` in
`src/main/java/net/whydah/sso/helidon/internal/ConfigUtils.java` builds the
Helidon `Config` that `WhydahProvider` reads via `ConfigUtils.getConfigValue(key)`
(used in `WhydahProvider.java` for `whydah_enabled`, `whydah_uri`,
`whydah_application_id`, `whydah_application_name`, `whydah_application_secret`).

## Precedence (first source added wins)

`dynamicConfig()` adds sources in this order, and only if the file is actually
present:

1. `local_config.properties` — project-root file, checked with `new File("local_config.properties").exists()` (via `hasConfigFile`)
2. `application.properties` — classpath, checked with `hasClasspathFile`
3. `application.yaml` — classpath
4. `META-INF/microprofile-config.properties` — classpath

Helidon's `Config.builder().addSource(...)` treats earlier-added sources as
higher priority, so a key defined in an earlier file in this list wins over
the same key in a later one. This is **not** the order you'd guess from
Helidon/MicroProfile conventions, where `microprofile-config.properties` is
often treated as the most specific override — here it's dead last.

This is proven by `ConfigUtilsTest.dynamicConfig()`
(`src/test/java/net/whydah/sso/helidon/internal/ConfigUtilsTest.java`): test
resources set `whydah_uri` to two different values —
`src/test/resources/application.properties` → `https://sso.whydah.org/` and
`src/test/resources/META-INF/microprofile-config.properties` →
`https://sso-mocroprofile.whydah.org/` — and the test asserts the
`application.properties` value wins, with the comment "will never happen
because microprofile config is overridden".

## The README gotcha: wrong override filename

`README.md` (line 51, "Config" section) tells users to put their local
overrides — `whydah_application_id`, `whydah_application_secret` — in a file
called **`local_override.properties`**. That filename does not exist anywhere
in the code. The actual mechanism in `ConfigUtils.hasConfigFile` /
`dynamicConfig()` looks for **`local_config.properties`** (project root,
resolved relative to the process's working directory, not the classpath).

If someone follows the README literally and creates `local_override.properties`,
`hasConfigFile("local_config.properties")` returns `false`, that source is
silently never added (`dynamicConfig()` has no fallback or warning for a missing
file — it just skips `addSource` for that one), and the app falls through to
whatever `application.properties`/`application.yaml`/`microprofile-config.properties`
already contains. There's no error; the override just quietly doesn't apply.

**Fix when debugging "my override isn't picked up":** check for a file literally
named `local_config.properties` in the working directory the process is started
from (not `src/main/resources`, not `local_override.properties`), and confirm
the key isn't already satisfied by a higher-precedence file. If you're editing
the README, the filename itself is wrong and should say `local_config.properties`.

## Dead code to be aware of

`ConfigUtils.buildConfig()` is a separate, `@Deprecated`, unused-by-production
method with a different (two-file, binary if/else) precedence scheme — it does
not include `application.properties` at all and is not what `getConfigValue`
actually calls. Don't use it as a reference for current behavior; the only
method wired into runtime lookups is `dynamicConfig()`.

## Classpath-existence check has a side effect

`hasClasspathFile()` doesn't just check existence — it opens the
`InputStream` and calls `prop.load(inputStream)` on it. For `application.yaml`
this `Properties.load()` call isn't valid YAML parsing, but the method treats
both a clean load and a caught `io.helidon.config.ConfigException` as "file
exists" (`hasClasspathFile = true` in both the `try` and the `catch`), so the
existence check still works for YAML despite not actually parsing it as YAML.
