# The Relocated Adventure

Servers below 1.18.2 have no Adventure they can be asked to use. Paper gained an Adventure API
earlier than that, but not MiniMessage, so the tiers below 1.18.2 need a copy of their own. From
1.18.2 upward every tier delegates to the server's Adventure, never unpacks anything, and never
builds a second classloader.

That copy ships as a jar inside the jar, at `internal-libs/adventure.jar`, and is loaded through a
child classloader. The rest of this page is why each of those two choices is what it is.

## Three modules

| Module | Contents |
|---|---|
| `text` | No source of its own. It shades Adventure and relocates `net.kyori` and `com.google.gson` under this library's own package. Published separately as `spigot-nms-text`, on its own version line |
| `text-impl` | Every class that **names** the relocated Adventure, plus the relocated jar merged in. Compiled at the oldest supported floor, so one jar loads on the oldest and newest servers alike |
| `core` | Embeds `text-impl`'s shadow jar as a file, and excludes `text` from flat shading |

`text-impl` resolves `:text` through a configuration with `isTransitive = false`. That is
load-bearing: `:text`'s published metadata still lists the raw `net.kyori` artifacts it relocated, so
a transitive resolve pulls unrelocated Adventure in alongside the relocated jar and defeats the
relocation entirely.

Embedding `:text` rather than `:text-impl` produces a nested jar full of Adventure classes with no
implementations in it, which every packaging check except one will pass and which throws
`ClassNotFoundException` on the first text call on every affected server.

## Why nested rather than shaded flat

Shaded flat, the relocated classes are ordinary class entries in the jar. `javac` has no notion of an
internal package, so every consumer can import them, and some will.

Dependency scoping does not fix this. A consumer compiled successfully against the shaded Adventure
with the dependency declared runtime-only, because scope metadata cannot hide bytes that are
physically present.

Java's classpath has no nested-jar support. Entries inside a jar are not classpath entries, so
`javac` cannot reach them at all. That property survives a consumer shading this library into their
own uber jar, because shadow copies the nested jar through byte for byte. Scoping could not provide
that, and shading the copy flat would undo it.

`verifyAdventureIsolation` holds the invariant at zero: outside the nested jar, no class may
reference the relocated package, in a signature or a body. There is no exemption list, because an
exemption list rots.

## Why a child classloader

Adding the extracted jar to the plugin's own classloader needs `URLClassLoader.addURL`, and
`setAccessible` on it fails on modern JVMs. The only route that still works reaches
`MethodHandles.Lookup.IMPL_LOOKUP` through `sun.misc.Unsafe`, which is already scheduled for removal.
A child loader uses `URLClassLoader` and parent delegation, neither of which is deprecated.

`ShimLoader` extracts the nested jar to disk first, because `URLClassLoader` cannot read a jar nested
inside a jar and the JDK ships no nested-jar URL handler. That is the same absence that stops `javac`
seeing those classes. Extraction behaves identically across every supported JVM.

`ShimLoader.configure(File)` chooses where. Call it from the plugin's `onEnable` with the plugin's
data folder. The default is the system temp directory, which works on a developer machine and is
wrong on hosted servers, where temp is routinely mounted `noexec` or read-only, and where the
resulting failure does not look like it has anything to do with Adventure.

## How the boundary holds

Delegation is parent-first. The child sees everything the plugin classloader has, so it can implement
`VersionedComponent` and `TextBundle`, resolving those `Class` objects by delegating upward. The
parent cannot see into the child, so no plugin, no consumer and no downstream plugin can reach the
relocated Adventure. Instances cross the boundary as `VersionedComponent`, which names nothing
relocated.

`ShimLoader.leakedToParent()` answers whether the relocated package is reachable from the classloader
that loaded `ShimLoader`. It must be `false`. If it is `true`, the nested jar has been unpacked into
loose classes somewhere in the chain and every consumer can import Adventure again.

## `TextBundle` is separate from `NmsBundle` on purpose

An `NmsBundleImpl` is loaded whenever *any* capability from its module is used. Some ladders reach a
low module for a capability that has nothing to do with text, on a modern server. An adapter that
referenced the text implementations directly would therefore drag the relocated Adventure onto a
server that has Adventure natively and never touches the shaded copy.

So `TextBundle` is the boundary interface. It lives on the plugin classloader, declares every text
capability without naming Adventure, and mentions only `VersionedComponent`, Bukkit types and
`String`. An adapter can reference it freely. `TextBundles.forModule(String)` resolves
`TextBundleImpl_<module>` through `ShimLoader.get()`, and only the tiers that use the relocated copy
go through it.

`fromJson` and `toJson` are how the two Adventure tiers exchange content. A JSON string carries a
component between the server's own Adventure and the relocated one without either side naming the
other's types. Inside the nested jar, a package-private interface serves the same purpose between the
relocated implementations, falling back to a JSON round trip for a component that came from a native
tier.

A method whose signature names a relocated type must not be declared on `NmsBundle`. A descriptor
alone is harmless, but each module's adapter *overrides* such a method, and verifying an override
loads the parameter type, which makes resolving any adapter resolve the relocated Adventure.

## What a contributor has to preserve

- Nothing outside `text-impl` may name the relocated package.
- `:core` embeds `:text-impl`, never `:text`.
- The nested jar's own classes must stay within the oldest supported floor. `verifyFloors` walks loose
  entries and cannot see inside a jar in a jar, so `verifyAdventureIsolation` checks that separately.
- `text` declares its own toolchain. Without it, the module inherits whichever JDK runs the build and
  republishes at that version, and the metadata locks out every consumer below it while the bytecode
  was fine all along. `verifyTextFloor` checks the artifact against the promise.
