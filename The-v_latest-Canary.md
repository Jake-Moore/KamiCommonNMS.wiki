# The v_latest Canary

`versions/v_latest` is the only module that resolves `paperDevBundle(highestPaperDep)`. Every other
module pins a fixed, older dev bundle for the Minecraft version it was written against. Bumping
`highestPaperDep` in `build.gradle.kts` therefore recompiles exactly one module, and that is the
point of it.

**Never delete or simplify anything under `versions/v_latest`.** Several classes in it are never
dispatched to on any server, which is what a reader looking for dead code will notice first.

## The gap it closes

A class lives in the module named for the earliest version it works on. See
[Modules and Java Floors](Modules-and-Java-Floors). That is correct for dispatch and bad for early
warning: it means the implementation a newest-version server actually runs is only ever compiled
against the old dev bundle of the module it happens to live in. A Paper API that code uses could be
removed, and the build would not notice until a server did.

`v_latest` closes that. It holds a copy compiled against the newest Paper this project claims, so a
Paper bump is a compile check across every capability rather than a version-string edit. If a copy
stops compiling, that is the finding. Fix it in both copies, and add a ladder branch if the two must
now genuinely differ.

## Twinned and untwinned classes

Two independent questions can be asked about a class in this module, and they do not have the same
answer.

**Does a ladder dispatch to it?** Some capabilities terminate at `v_latest`, so a newest-era server
runs the copy in this module. Others terminate lower, and this module's copy is compiled and never
constructed on any server. Only the ladder answers this. See [Dispatch](Dispatch).

**Does it declare a twin?** A class that mirrors an implementation in a lower module says so in its
class javadoc, in a fixed form:

```
The 26.x twin of {@code ChatColor_1_16_R2} in {@code versions/v1_16_R2}, and the only reason it
exists is to be compiled.
```

That sentence is machine-read, and it is what `verifyLatestTwins` uses to find the pair. The pairing
is **declared, not guessed from the name**, because guessing would have to know which lower module
each copy belongs to and would pair the wrong two the day a module is added.

A class with no such sentence has no counterpart it is meant to match. Its lower-module equivalent
was forked precisely because an API changed between the eras, so the two are *meant* to differ and
comparing them would be wrong.

Neither answer implies the other. A class can be dispatched to on the newest era and still declare a
twin, because the same source serves both eras and the two copies exist only to be compiled against
different Paper versions. Do not infer one property from the other; check the ladder for the first
and the javadoc for the second.

## Why some ladders never reach it

`v_latest` targets a higher Java floor than the servers below it can run, because the Minecraft
release it compiles against requires that JVM. A ladder that ended at `v_latest` for a capability
whose implementation has never needed to change would route every older server into a module their
JVM cannot load.

That has happened. Raising the module's floor while several capabilities still fell through to it
killed the version below with `UnsupportedClassVersionError` on the adapter itself, the moment any of
those capabilities was touched. The fix was to fork those implementations into a module at the lower
floor and give each ladder a branch above the fallthrough, keeping the `v_latest` copy compiled.

**Both copies stay.** Deleting the `v_latest` copy in favour of the fork trades a build failure for a
runtime one. Both copies carry javadoc saying which range they serve and that the other copy is
deliberate.

`verifyFloors` cannot see this class of mistake and structurally never will: it reads bytecode, and
the whole reason modules are resolved by name is that no lower-floor class references them. Only
`verifyDispatchFloors`, which evaluates the ladders themselves, catches it.

## `verifyLatestTwins`

A `v_latest` copy only warns about what it **mirrors**. A method added to the dispatched tier and not
to the copy leaves the compile check running against a smaller surface than the one that ships, and
every other check passes.

`verifyLatestTwins` compares each `_LATEST` class against the twin its javadoc names. It reads the
shaded jar rather than the source, because the jar is what ships and because the two copies target
different JVMs, so a build cannot load both.

What "same surface" means here:

- every public and protected method and constructor, as visibility plus `static` plus `abstract` plus
  name plus JVM descriptor, so a changed parameter or return type is a difference;
- the superclass and the directly implemented interfaces.

Each twin's own internal name is normalised on both sides before comparison, because a factory
returning its own type is the same declaration in both copies.

Deliberately excluded: private and package-private members, fields, method bodies, javadoc, and
synthetic members including the bridges javac derives from the two lists above. The twins are not
byte-identical and are not required to be. They carry different class names and each names its own
type in `instanceof` and in the constructors it calls.

Interfaces are compared because a twin once implemented the wrong one while declaring identical
methods, so the two answered an `instanceof` differently, and console logging would have been
silently downgraded the moment a ladder reached it.

The check also asserts a floor on how many classes declare a twin. Deleting the javadoc sentence is
the obvious way to silence a failing comparison, and lowering that number is what that move now costs.

## The other half of the rule

`verifyDispatchFloors` enforces the requirement from the opposite direction: any implementation a
newest-era server reaches **through a module other than `v_latest`** must have a twin in `v_latest`,
or the build fails naming it. Without that, a capability can quietly drift out of the canary set and
no Paper bump will ever compile-check it again. Several had, before that check existed.

A capability that genuinely never runs on the newest era is exempt, by name, in `noLatestByDesign` in
that script. The exemption is kept honest in both directions: the check fails if an exempt name ever
does gain a twin, which would mean the exemption is now hiding a real comparison.

## The rule to follow

If you change a method on a dispatchable tier, change its twin identically. If you add a class that a
newest-era server will reach through a lower module, add its twin and the javadoc sentence naming it.
