# What The Checks Cover

The `gradle/verify-*.gradle.kts` family checks **packaging**: floors, shading, adapters, isolation,
metadata. None of it checks what a serializer emits or what arrives at a client. All of it passed
while a click event reached no client below a whole tier boundary, for nine releases.

Knowing which question each check answers is the difference between trusting a green build and
knowing what it did not look at.

## The six

Each is applied from the module it verifies, and each attaches itself to a task that `build` reaches,
so a plain `gradle build` runs all of them. Publishing runs them too.

### `verifyFloors` (`:core`)

Reads every class in the shaded jar, from the constant pool, without loading anything.

- **Ceiling per area.** Every class is within the floor declared for the module it came from. A
  dependency bump that raises shaded bytecode fails here, naming the class.
- **No downward references.** No class in a lower-floor area symbolically references one in a higher
  floor. Every floor can be individually correct while a single static construction re-couples them
  and takes out every older server.
- **Metadata matches bytecode.** The published `org.gradle.jvm.version`, on every declared variant
  rather than the first one found. A correct artifact nobody can resolve is still broken, and a
  release has shipped that way.

It also fails if `shadowJar` grows a classifier, which would publish the shaded jar under a
classifier and leave the thin jar at the primary coordinate.

Cannot see: dispatch, and anything inside the nested Adventure jar.

### `verifyNmsBundles` (`:core`)

Reflection buys the ability to ship modules targeting different JVMs and gives up the compiler's
guarantee that `:core` can reach them. This buys most of that back, by reading bytecode rather than
loading classes, since a build cannot load a module compiled for a newer JVM than it is running on.

- Every module declared in `settings.gradle.kts` has an `NmsBundleImpl` in the shaded jar, and each
  one references `NmsBundle`.
- Every module named at a dispatch site actually exists. A misspelled module name used to pass every
  check and throw `ClassNotFoundException` at runtime.
- Every capability a dispatch site asks a module for is **declared** by that adapter, rather than
  inherited from `NmsBundle`'s throwing default. A module that never implements a capability still
  compiles, still ships, still has an adapter, and then throws on exactly the Minecraft versions that
  route to it.
- Nothing names an `NmsBundleImpl` statically. One such reference re-couples `:core` to a module's JVM
  target and takes out every older server.

It derives helper method names rather than listing them, because a hardcoded list meant an IDE rename
silently dropped every capability that helper mediated while the build stayed green.

### `verifyDispatchFloors` (`:core`)

The only check that can see a ladder sending an old server to a module its JVM cannot load.
`verifyFloors` structurally cannot: resolving modules by name means no static reference exists for it
to find.

It parses the ladders as source, across both `:core` and `:api`, and evaluates the comparisons. For
every Minecraft version in its table it works out which module each ladder would select, and asserts
that module's floor is loadable on the JVM that Minecraft version runs on. It never loads a version
class and never runs a provider.

It also carries three assertions about its own correctness:

- The version encoder it reproduces is checked against known values spanning both eras, because it
  cannot call the real one. The real encoder ships in a dependency taken `compileOnly` and never
  bundled, so the copy on the compile classpath is not necessarily the copy that runs.
- Every `f(...)` a ladder can reach is named explicitly and must still delegate to the real parser. A
  new one that nothing has seen fails the build rather than being assumed correct.
- Every `forModule` call in a scanned file must land in exactly one parsed ladder. If the parsing
  regexes stop matching, ladders vanish and a check evaluating nothing would report success.

Its table includes versions that do not exist yet, on both sides of the era boundary. That is the
point: gating on the newest release anyone has seen leaves the next patch release unmodelled, and it
would fall into whatever sits below the fallthrough.

A ladder it cannot decide from the version integer is a failure, not a skip. Those are listed by name
in `handChecked`, and the check also fails if a listed ladder becomes decidable, so the exemption
cannot hide a real result.

It carries the `_LATEST` twin requirement as well. See
[The v_latest Canary](The-v_latest-Canary).

### `verifyLatestTwins` (`:core`)

Compares each `_LATEST` canary against the twin its javadoc names, on public surface, superclass and
directly implemented interfaces. Covered in full on
[The v_latest Canary](The-v_latest-Canary).

### `verifyAdventureIsolation` (`:core`)

- `internal-libs/adventure.jar` is present. A build that drops it produces a library that cannot
  render text on the versions that need it.
- It holds the relocated Adventure **and** the implementations, not just the library.
- Nothing outside it references the relocated package, in a signature or a body. Zero, with no
  exemption list.
- No relocated class is loose in the jar, where it would be a classpath entry and importable.
- The nested jar's own classes are within the oldest supported floor. `verifyFloors` walks loose
  entries and cannot see inside a jar in a jar, so without this the classes that moved in there
  stopped being floor-checked at all.

### `verifyTextFloor` (`:text`)

`spigot-nms-text` declares a floor that is a promise about bytecode the module does not itself
produce, since every class in it comes from Adventure. So the promise is checked against the
artifact, in case an Adventure release raises its own bytecode. The metadata is checked too, on every
variant, and the classifier guard is the same one `verifyFloors` carries.

## The design rule they share

Every one of these carries a minimum-count guard. A walker that matches nothing passes forever, and a
check that quietly stops matching is worse than no check, because it reports success. When one of
those thresholds fails, the answer is to find out why the count moved, not to lower the number.

The same principle governs their handling of anything unrecognised. An unrecognised package gets the
strictest floor rather than a pass. An undecidable ladder fails rather than being skipped. A module
absent from the floor table fails rather than inheriting a default. And every exemption list is
asserted still to be necessary, so an exemption cannot outlive its reason.

## What checks behaviour

Nothing here. Behaviour is checked from a running server, through KamiCommon:

| Command | What it proves |
|---|---|
| `/kc nmsversion` | What the library detected the server as |
| `/kc nmsproviders` | Every provider resolves on this server, and which implementation each one got. Touching each provider on purpose is what turns a floor mismatch into a named failure instead of something that surfaces later from unrelated code |
| `/kc texttest` | Text, chat events and item hovers render as intended, from a console, on any version |

Changes here that affect text, chat events or item hovers should be proven there before release. A
green build is evidence about packaging only.
