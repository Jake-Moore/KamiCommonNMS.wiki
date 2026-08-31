# Adding a Minecraft Version

Every file that has to be touched, in the order that lets the build tell you when a step is missing.

This page assumes [Dispatch](Dispatch), [Modules and Java Floors](Modules-and-Java-Floors) and
[The v_latest Canary](The-v_latest-Canary).

## 0. Establish whether a new module is needed at all

Most Minecraft releases need nothing. The library supports versions it has no module for, because a
release that changed nothing this library touches is served by the module below it. The published
"last NMS update" routinely lags the newest Minecraft version, and that is the normal state rather
than a gap.

Raise `highestPaperDep` in `build.gradle.kts` and build. `v_latest` is the module that recompiles, so
a break shows up there. If everything compiles, there is probably nothing to fork, with the caveat
that compiling proves the code still links against the new API and not that it still does the same
thing. A method that kept its signature and changed its semantics passes this and has to be caught on
a server.

If something does break, find out **what** rather than assuming. The method that has worked: compile
the unchanged sources against the old dev bundle and against the new one, and compare every emitted
class's external symbolic references. Classes with identical references serve both releases unchanged.
Follow it with a byte-level diff of the same two builds, which covers the case where javac inlines a
static final constant and changes behaviour without changing any reference. Fork only what the
comparison names, plus anything the dispatch root drags in with it: a world implementation that must
fork usually pulls its chunk chain along, because those types are named from it.

That comparison is the only reliable way to decide the fork set. It is not derivable from release
notes, and the answer is usually much smaller than it looks.

## 1. `settings.gradle.kts`

Add `include("versions:<module>")`.

Name the module for the **first** version it serves, not the last.

## 2. `gradle/module-floors.properties`

Add the module's Java floor: the JVM that Minecraft version required, not the JVM you are building
on. A module with no entry fails the build with a message saying so, which is deliberate.

Put it under the comment block for the era it belongs to, and extend that block's explanation if the
module is there for a reason the existing text does not cover.

## 3. `versions/<module>/build.gradle.kts`

For a module that needs NMS internals:

```kotlin
plugins {
    id("io.papermc.paperweight.userdev")
}

dependencies {
    paperweight.paperDevBundle("<the dev bundle for this release>")
    // whatever shared abstract classes the copied implementations extend
    compileOnly(project(":versions:v1_13_R1"))
}

// From 1.20.5 onward, ship Mojang-mapped rather than reobfuscated.
paperweight.reobfArtifactConfiguration =
    io.papermc.paperweight.userdev.ReobfArtifactConfiguration.MOJANG_PRODUCTION
```

The emitted target and the declared variant metadata come from the floor table. The toolchain is set
by `versions/build.gradle.kts`. Do not set either here.

Two things to check rather than copy:

- **The dev bundle coordinate shape is not the same across eras.** Existing modules show more than
  one form. Which form a given release publishes under is a fact about that Paper release and cannot
  be derived from this repository; take it from Paper's own repository listing.
- **The shared toolchain is chosen by module name.** `versions/build.gradle.kts` gives every module
  one toolchain and names the exception explicitly. If the new release's `paper-api` requires a JDK
  newer than that shared toolchain to *read*, that file must be edited as well, because javac has to
  run on a JDK new enough for the class-file version on its classpath. This is separate from the
  emitted target and neither one substitutes for the other.

A module that needs no NMS internals needs no paperweight, only its `compileOnly` server API pin.

## 4. The implementation classes

Copy the implementations the comparison in step 0 identified, into
`versions/<module>/src/main/java/...`, named for the module.

Both copies stay. The lower-floor fork and the `v_latest` copy serve different eras and are
deliberately duplicated. Give each one javadoc saying which range it serves and that the other copy
is intentional, or the next reader deletes one of them.

## 5. `NmsBundleImpl`

Create `versions/<module>/src/main/java/com/kamikazejam/kamicommon/nms/bundle/<module>/NmsBundleImpl.java`,
implementing `NmsBundle` and overriding one accessor per class the module ships.

Adding a class to a module without adding its accessor here means `:core` cannot reach it. Override
only what the module implements; every other capability inherits a default that throws and names the
adapter.

## 6. `core/build.gradle.kts`

Add the module to `plainVersions` or `reobfVersions`. Between them they must account for every
`versions:` entry in `settings.gradle.kts`.

A module shipping Mojang-mapped goes in `plainVersions` even though it uses paperweight. Only modules
whose output is reobfuscated back to Spigot mappings go in `reobfVersions`.

## 7. The ladders

For every capability that forked, add a branch **above** the fallthrough, in the ladder that decides
that capability. Ladders live in `core/src/main/java/com/kamikazejam/kamicommon/nms/provider/` and in
`api/src/main/java/com/kamikazejam/kamicommon/nms/provider/`, plus the sites listed on
[Dispatch](Dispatch) that are not `Provider` subclasses. Do not assume they are all in one package.

Write the branch as an upper bound on the era, not on a release:

```java
// everything below the calendar era
if (ver < f("26")) {
    return NmsBundles.forModule("<module>").capability();
}
```

A guard written as `ver <= f("<the newest release>")` excludes the next patch release of that same
line and drops it into whatever sits below.

Add a comment saying which module the branch selects and why, the same as every other branch.

## 8. `v_latest`

If the new module forks something `v_latest` already holds, the `v_latest` copy stays and gains the
javadoc sentence naming its twin and the module the twin lives in, in the exact form the other
`_LATEST` classes use. `verifyLatestTwins` reads that sentence.

If the new module is now what a newest-era server reaches for a capability that previously came from
elsewhere, the reverse applies: `v_latest` needs a twin for it, or `verifyDispatchFloors` fails
naming the class.

Either way, the twin and the tier must declare the same public surface, superclass and interfaces.

## 9. `build.gradle.kts`

- `highestPaperDep`, if the newest supported Paper moved. This is what `v_latest` resolves and what
  the aggregated javadoc header states.
- `commonDependencies`, if a shared library cannot read the new version. This has been a hard
  requirement rather than hygiene: a version-parsing library that reads only a single-digit major
  throws from a static initializer on the first config load of a calendar-era server, and an NBT
  library without the new version's constants is equally fatal.
- `VERSION`. **A merge to `main` publishes immediately and overwrites whatever sits at that
  coordinate.** The publish workflow skips rather than overwrites when the version already exists, so
  a forgotten bump means the change silently does not ship rather than replacing a good release, but
  the bump is still the step that makes it ship.

## 10. `gradle/verify-dispatch-floors.gradle.kts`

Add the new Minecraft version, and the JVM it runs on, to `serverJvms`. That table is the server's own
requirement, not this project's.

If the new version opens or closes an era, add entries on **both** sides of the boundary, including
versions that do not exist yet. A table that stops at the newest known release leaves the next patch
release unmodelled, which is exactly where a fallthrough mistake hides.

## 11. Optional, and worth not forgetting

- `README.md` carries a floor table and a module-layout explanation. Update it if the new module
  changes what either says.
- `.idea/runConfigurations/` carries a per-version build configuration. It is an IDE convenience and
  nothing depends on it.
- `renovate.json` freezes the per-module server API pins by rule, because they are the architecture
  rather than outdated dependencies. Confirm the new pin's coordinate is covered by that rule; if the
  new module introduces a coordinate the rule does not name, add it, or a grouped update will
  eventually collapse it onto some other version.

## Telling whether it worked

### The build

```
sh gradlew build
```

`./gradlew` fails: the wrapper is tracked mode 644.

Continuous integration builds twice, with `MC_SERVER_NEWEST_API=false` and then `true`, which swaps
the generic server API `:api` and `:core` compile against between the oldest supported release and
the newest Paper. Do both locally before opening the pull request, because a change can compile
against one and not the other.

Every verification task runs on `build`. What each failure means here:

| Failure | Almost always |
|---|---|
| `versions/<module> has no entry in gradle/module-floors.properties` | Step 2 skipped |
| `versions/<module> has no compiled output` | Step 6 skipped, so nothing built the module |
| `these version modules have no NmsBundleImpl in the shaded jar` | Step 5 or step 6 skipped |
| `a dispatch site asks for a module that does not exist` | Module name misspelled in a ladder |
| `a dispatch ladder asks a module for a capability its adapter does not implement` | Step 5 is incomplete: the accessor is missing from `NmsBundleImpl` |
| `a dispatch ladder selects a module built for a newer JVM than the server runs on` | A branch is missing above a fallthrough, or the new floor is wrong |
| `have no _LATEST twin in versions/v_latest` | Step 8, first half |
| `a canary and the twin it mirrors no longer declare the same public surface` | Step 8, second half: one copy was edited |
| `a lower-floor class names a higher-floor one` | Something outside a module names a version class directly instead of going through `NmsBundles.forModule` |
| `only N ladder sites and M decisions` or any similar count | A check has stopped matching the source it reads. Find out why the count moved; do not lower the number |

### The server

The build proves packaging. It proves nothing about behaviour, and it has been fully green on jars
with capabilities that reached no client at all.

On a real server of the new version:

- `/kc nmsversion` reports what the library detected. If this is wrong, nothing downstream can be
  right.
- `/kc nmsproviders` resolves every provider from the console and prints which implementation each one
  got. This is where a floor mismatch surfaces as a named failure rather than as an unrelated error
  later, and where an unexpected module name tells you a ladder branch is in the wrong place.
- `/kc texttest` exercises text, chat events and item hovers. Run it if anything in this change
  touched them.

Then run the same three on the version **below** the new module's lower bound. That is the branch that
just changed shape, and it is the one nothing else has looked at.
