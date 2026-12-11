---
name: whydah-helidon-resource-authorization-pattern
description: Explains how a consuming Helidon-MP REST resource actually secures an endpoint with Whydah-HelidonProvider — @Authenticated plus @RoleValidator.Roles(subjectType=SERVICE), not @RolesAllowed (commented out as "Not working right now") — and that the custom @Authentication/@Authentications annotations this provider advertises via supportedAnnotations() are dead at runtime because the annotation-reading branch is commented out of WhydahProvider.syncAuthenticate(). Use when writing or reviewing a @Path resource class in a Helidon-MP app that depends on this provider, or when someone tries to annotate an endpoint with @Authentication/@Authentications/@RolesAllowed expecting it to do anything.
---

# Securing a Helidon-MP resource with Whydah-HelidonProvider

The only real example in this repo is
`src/main/java/net/whydah/sso/helidon/WhydahServicesAuthResource.java`. Copy
its pattern, not the commented-out alternatives sitting right above it in the
same file.

## The live pattern

```java
@Path("/whydah/services")
@Authenticated
public class WhydahServicesAuthResource {

    @GET
    @RoleValidator.Roles(value = "service_verified", subjectType = SubjectType.SERVICE)
    public String adminResource(@Context SecurityContext securityContext,
                                 @Context ContainerRequestContext requestContext) {
        ...
    }
}
```

- `@Authenticated` (`io.helidon.security.annotations.Authenticated`) goes on
  the **class**, turning authentication on for all its endpoints.
- `@RoleValidator.Roles(value = "<role>", subjectType = SubjectType.SERVICE)`
  (`io.helidon.security.abac.role.RoleValidator`) goes on the **method**, and
  is what actually enforces a role. The repo's only real usage checks
  `subjectType = SubjectType.SERVICE` — this provider's main production path
  (`WhydahProvider.syncAuthenticate()`) only ever calls
  `AuthenticationResponse.successService(...)` for real (non-stub) tokens, so
  there is currently no code path that populates a `SubjectType.USER`
  principal outside the disabled/stub branch. Don't assume `USER`-typed role
  checks have been exercised against a real token here.
- `README.md`'s "REST endpoints" section shows the same pattern stacked twice
  — `@RoleValidator.Roles(value = "service_verified", ...)` plus
  `@RoleValidator.Roles(value = "stub_service", ...) //Used for testing` — to
  let a stub-mode caller through too. If you copy that second line into a
  real endpoint, see the `whydah-helidon-disabled-bypass-gotcha` skill before
  you do: it becomes a live bypass if `whydah_enabled` is ever false/unset in
  that environment.

## What's commented out, right next to the live code, and why it doesn't work

In `WhydahServicesAuthResource.java`, directly above the real
`@RoleValidator.Roles` line, sit three commented-out annotations on the same
method:

```java
//    @Authentication(value = "user",
//            roles = {"user_role"},
//            scopes = {"tfm2rec_read", "tfm2rec_write"})
//    @Authentication(value = "service",
//            type = SubjectType.SERVICE,
//            roles = {"service_role"},
//            scopes = {"tfm2rec_read", "tfm2rec_write"})
//    @RolesAllowed("service_verified") - Not working right now.
```

Two different dead ends here, for two different reasons:

1. **`@RolesAllowed`** (standard `javax.annotation.security`) is explicitly
   flagged in the comment itself as "Not working right now" — don't reach for
   it as a shortcut for role checks on this provider; use
   `@RoleValidator.Roles` instead.

2. **`@Authentication` / `@Authentications`** (`net.whydah.sso.helidon.Authentication`,
   `net.whydah.sso.helidon.Authentications` — this repo's own annotations,
   `@Repeatable` via `Authentications`) look like the intended declarative way
   to describe per-endpoint auth requirements (principal name, `type`,
   `roles()`, `scopes()`). They are *not* dead by omission — the provider
   actively advertises support for them:

   ```java
   // WhydahProvider.java
   @Override
   public Collection<Class<? extends Annotation>> supportedAnnotations() {
       return Set.of(Authentication.class);
   }
   ```

   But the only code that would ever read an `@Authentication`/`@Authentications`
   annotation off a resource method — the `securityLevels()` /
   `filterAnnotations(Authentications.class, ...)` loop — is commented out
   inside `syncAuthenticate()` in `WhydahProvider.java` (the large `/* ... */`
   block right after the real `return` statements, roughly lines 124–151).
   `syncAuthenticate()` always returns before reaching that block, so even if
   you annotate a method with `@Authentication`, nothing in the live request
   path ever inspects it. `supportedAnnotations()` being non-empty is a red
   herring: it affects what Helidon's security filter collects into
   `EndpointConfig`/`SecurityLevel`, but the provider never looks at what it
   collected.

   The *only* place `Authentication` is actually instantiated and used in this
   codebase is `net.whydah.sso.helidon.internal.TestStubs` —
   `buildStubUser()` / `buildStubService()` build anonymous `Authentication`
   implementations purely as plain data objects, passed straight into
   `WhydahProvider.buildSubject(Authentication)` to construct the stub
   `Subject`s used when `whydah_enabled=false`. That's object construction,
   not annotation processing — it has nothing to do with reading annotations
   off a `@Path` resource. If you put `@Authentication(...)` on your endpoint
   expecting roles/scopes to be enforced from it, nothing will happen; traffic
   is authorized only by whatever `@RoleValidator.Roles` says, independent of
   any `@Authentication` annotation present or absent on the same method.

## Practical takeaway when writing a new resource

- Put `@Authenticated` on the class.
- Put one or more `@RoleValidator.Roles(value = "...", subjectType = SubjectType.SERVICE)`
  on each method that needs a role check (stack several if you need to accept
  more than one role, following the README's pattern).
- Do not add `@RolesAllowed` expecting it to do anything.
- Do not add `@Authentication`/`@Authentications` expecting it to do anything
  outside of hand-building a stub in a test — there is no live annotation
  reader for it in `syncAuthenticate()` as the code stands today.
- If you actually want to wire up `@Authentication`/`@Authentications`
  support, the dead code block in `WhydahProvider.syncAuthenticate()` is the
  starting point to resurrect — but today it's inert, and `supportedAnnotations()`
  returning `Authentication.class` overstates what the provider does.
