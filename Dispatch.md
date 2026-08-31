# Dispatch

How a running server turns into a concrete implementation, and why the answer is never the module
name.

## The version integer

`NmsVersion.getFormattedNmsInteger()` packs the server's Minecraft version into an `int` that sorts
in release order, so a comparison can be written as `ver <= f("1.16.5")` instead of parsing strings
at every branch. `Provider.f(String)` converts a literal the same way, through
`NmsVersionParser.getFormattedNmsInteger`.

The packing has two eras, because Minecraft left `1.x` behind for calendar versions. Legacy versions
are packed textually rather than arithmetically, so `1.21.10` is `"1" + "21" + "10"`, which is
`12110` and not `1220`. The result is therefore not a fixed width: four digits for most `1.x`
releases, five once the patch reaches two digits, six for every calendar version. Compare it, never
slice it. `NmsVersion`'s class javadoc carries the full table and the derivation.

The two eras cannot collide, because legacy packing tops out below the lowest calendar value. That
is what makes `if (ver < f("26"))` the correct way to write a fallthrough that must not catch the
calendar era. Writing it as `ver <= f("<the newest release anyone has seen>")` silently excludes
every later release in the same line, and routes it into whatever sits below the fallthrough.

## The ladder

Each capability has one `Provider<T>` subclass. `Provider` lives in `:api`; the subclasses live in
`core/src/main/java/com/kamikazejam/kamicommon/nms/provider/`, with two exceptions covered below.
`Provider.get()` lazily calls `provide(int)` on first use and caches the result, so a ladder is
evaluated once per provider instance. `NmsAPI` holds one instance per capability.

`provide(int)` is an `if` chain ending in a fallthrough. Every branch resolves a module by name and
asks it for one capability:

```java
if (ver <= f("1.16.5")) {
    return NmsBundles.forModule("v1_16_R3").blockUtil();
}
```

**The ladder is the only thing that decides which module a server gets.** A module name says where
an implementation *starts*, never where it stops, because a class lives in the module named for the
earliest version it works on. Reading a few modules and inferring coverage from what is present in
them produces confident wrong answers: it has yielded a capability declared unimplemented below one
release when the real gap was a different range entirely, and a whole module declared dead when the
ladder reached it.

The breakpoints differ per capability, which is why this is a chain of comparisons rather than a
lookup table keyed by version. One capability may change at a Bukkit API addition, another at an NMS
remapping, another never. A single table would force every capability to share one set of
boundaries, and each boundary would then have to be justified for capabilities it has nothing to do
with.

Every branch carries a comment saying which module it selects and why. Keep that up. The layout no
longer explains itself.

## Dispatch sites that are not `Provider` subclasses

Not every ladder is a `Provider`. Reading only the `provider` package misses these:

| Site | Why it differs |
|---|---|
| `NMSWorldWrapper` | Extends `NMSWrapper`, because the selection also takes a `World` argument |
| `VersionedComponentSerializer.bundleFor(int)` | A public static ladder, shared with `VersionedComponentUtil` so both reach the same module for the same server. Two ladders meant two component implementations on one server |
| `PreSpawnSpawnerAdapter.getSpawnerAdapter()` | A static factory, dispatching on the server fork's event history rather than on an API break |
| `WorldEditHook`, `WorldGuardHook` | Dispatch on the WorldEdit or WorldGuard plugin version, not the Minecraft version. Routed through the same mechanism anyway, because naming a WorldGuard 7 class statically breaks an old server whether or not WorldGuard is installed |
| `ItemNbtProvider`, `ItemTextProviderPre_1_17` | Ordinary `Provider` subclasses that live in `:api` rather than `:core`, because they are resolved from inside the nested Adventure jar. That classloader can see `:api` by parent-first delegation and cannot see `:core`. See [The Relocated Adventure](The-Relocated-Adventure) |

`gradle/verify-dispatch-floors.gradle.kts` scans both `:core` and `:api` for this reason, and fails
on a ladder it cannot decide rather than skipping it.

## `NmsBundles.forModule`

Every branch above ends at the same place. `NmsBundles.forModule(String)` is the only site in the
library that loads a `versions/*` class reflectively, and it resolves
`com.kamikazejam.kamicommon.nms.bundle.<module>.NmsBundleImpl` from the Gradle module name.

**The indirection is not stylistic.** Every `provide(int)` is declared to return an abstract type and
then constructs a subclass. That forces the verifier to perform an assignability check, and the
check loads the subclass. A `new Teleporter_LATEST()` sitting in a branch that an old server never
takes therefore stops the whole provider from loading on that server, with
`UnsupportedClassVersionError`, before any method runs. Resolving the module by name defers that load
until the branch is actually taken, which is what allows each module to target the JVM its own
Minecraft version required. See [Modules and Java Floors](Modules-and-Java-Floors).

**One site, not fifteen.** Fifteen `Class.forName` call sites would be fifteen surfaces to keep in
step. The per-version implementation class names are irregular enough (`Teleporter1_8_R1`,
`ChunkProvider_1_21_4`, `BlockUtil_LATEST`) that deriving them from a version string is not safe.
The adapter name is regular and derived from the module name instead, and everything inside a module
stays statically typed: an `NmsBundleImpl` names its own classes as ordinary compile-time calls.

The lookup is by string, so `com.kamikazejam.kamicommon.nms.bundle.*` must not be renamed or
relocated. `spigot-jar` relocates only third-party packages, so KamiCommon as shipped is safe, but a
consumer shading this library under its own relocation rules would break it.

Results are cached per module, and `Provider` caches its own capability, so in steady state neither
the map nor `Class.forName` is touched again.

## `NmsBundle`, and what happens when a capability is missing

`NmsBundle` declares every capability with a default that throws. A module implements only what it
ships, so adding a capability to the interface is source-compatible with every existing module.

Three failures are distinguishable by their message:

- **The adapter has no override.** The inherited default throws `UnsupportedOperationException`
  naming the adapter class, which names the module. A ladder pointing at the wrong module says so
  rather than returning `null`.
- **The class is absent.** `ClassNotFoundException` becomes an `IllegalStateException` saying either
  the module was excluded from the shaded jar or a dispatch table names a module that does not
  exist.
- **The module needs a newer JVM.** `UnsupportedClassVersionError` becomes an `IllegalStateException`
  naming the module and the server's Java version, and stating that this is a server configuration
  problem. Without that translation the server receives an `Error` from the class loader naming a
  relocated class nobody recognises.

`verifyNmsBundles` fails the build on the first two, and `verifyDispatchFloors` on the third. See
[What The Checks Cover](What-The-Checks-Cover).

## The text counterpart

`TextBundles.forModule(String)` is a second resolver with the same shape, for the implementations
that live inside the nested Adventure jar. It is separate on purpose: `NmsBundles` loads from the
plugin classloader, and these come from the child loader that holds the relocated Adventure. See
[The Relocated Adventure](The-Relocated-Adventure).

## Checking what a server actually selected

`/kc nmsproviders` from KamiCommon resolves every provider from the console and prints the
implementation each one returned, including the ones that are absent by design on that version. It
runs the ladders on the machine the answer is about, which reading them cannot.
