# Modules and Java Floors

Every module under `versions/` targets the JVM its own Minecraft version required, rather than one
number for all of them. That is the reason `:core` resolves modules by name instead of naming them,
and it is the source of a family of failures worth recognising on sight.

## Why the floors differ

Bytecode is forward compatible and never backward. A Java 8 class runs on Java 25; a Java 21 class
cannot load on Java 8 at all. A single toolchain across every module therefore forces the whole
library up to the highest floor any one module needs, and the oldest servers stop loading it. That
is not a warning at the point of use: the plugin dies in the class loader on its main class before
anything else runs, the server reaches `Done` and runs normally without it, and the failure is one
line loud and then silent.

So each module compiles to the class-file version its own Minecraft release ran on. The floors are
not a policy choice; they are what those server versions required. `gradle/module-floors.properties`
holds them, one entry per module, with the reason each module sits where it does. Read it there.

A module with no entry fails the build. Inheriting whatever the build happened to be running is how
every module ended up sharing one floor in the first place.

## Floor is not toolchain

Four settings decide what a module targets, and none of them substitutes for another. They are
documented in `gradle/module-floor.gradle.kts`, which `:api` and `:core` apply directly; the version
modules receive the same four from `versions/build.gradle.kts`.

| Setting | What it controls |
|---|---|
| toolchain | Which JDK javac **runs on**. It must be new enough to *read* the class files on the compile classpath, which is unrelated to what the module emits |
| `TargetJvmVersion` on `compileClasspath` | What the **resolver** asks for. Gradle rejects a dependency declaring a higher `org.gradle.jvm.version` than the consumer asks for, before javac runs, so `options.release` cannot reach this |
| `options.release` | What javac **emits**, and the only one of the four that decides whether an old server can load the class |
| `sourceCompatibility` / `targetCompatibility` | What the outgoing variant **declares** to consumers. Gradle derives `org.gradle.jvm.version` from this, and `options.release` does not feed it |

Getting the last one wrong produces an artifact whose bytecode is correct and which nobody can
resolve. A release has shipped unusable that way.

The version modules keep a toolchain above their floor deliberately. Paperweight runs its workers in
the module's toolchain JVM, so a module emitting older bytecode still runs javac and paperweight on a
modern JDK. That pairing is what allows the paperweight plugin version in use, whose own task classes
are compiled for a recent JVM: no module hosts them on anything lower. `versions/build.gradle.kts`
records this, and reads the floor table rather than keeping its own copy.

There were three copies of that table once. Raising one module updated two of them, and the audit run
against the stale third reported no violations, because it was asking the wrong question. Anything
that needs the floors reads the properties file.

## Which module a class belongs in

**A class lives in the module named for the first version it works on.** The module name is a lower
bound, and the ladder in `:core` decides where the class stops being used. See
[Dispatch](Dispatch).

This convention is the inverse of the one the older module names imply, and it follows directly from
the floors. A class serving a version onward must compile at that version's floor, which means it
must sit in a module at that floor. Placing it in the newest module instead makes every older server
fail with `UnsupportedClassVersionError` the moment it touches that provider, even though the code
itself would have run fine.

Two consequences:

**Moving a class up the ladder means re-checking the branch below it.** If an implementation turns
out to need a newer server than its branch claims and its lower bound is raised, the versions it
vacates fall to the branch beneath, and that branch has never been compiled against them. Verify that
it can be, for every version it just absorbed. Raising one component implementation handed several
releases to an implementation that had never been built against any of them.

**Duplication is sometimes correct.** Two modules may hold identical code. The code is the same
because the behaviour is the same; what differs is the JVM the module targets. Reaching across to
share one copy would drag the higher floor onto the lower server. Fork it, name it for the version it
starts at, and say so in a comment.

## Reading an `UnsupportedClassVersionError` that names a module

It is a floor mismatch, not a build break. The bytecode is exactly what it was asked to be. Two
distinct causes:

**A ladder routes a server to a module above that server's JVM.** The load happens when the branch is
taken, so it appears on exactly those Minecraft versions and nowhere else.
`NmsBundles.forModule` catches the error and rethrows it as an `IllegalStateException` naming the
module and the server's Java version. `verifyDispatchFloors` is the only check that can see this
before release, because resolving modules by name means there is no static reference for a bytecode
scan to find.

**A lower-floor class names a higher-floor one.** The JVM resolves referenced classes during
verification rather than lazily, so a Java 8 class whose method merely mentions a higher-floor class
throws at link time on an old server, before that code path is reached. `verifyFloors` catches this
by comparing every class's constant pool against the floor table. The fix is to route through
`NmsBundles.forModule(...)` rather than to lower the other module.

## Reobfuscated and plain modules

`core/build.gradle.kts` keeps two lists, `plainVersions` and `reobfVersions`. Between them they must
account for every `versions:` entry in `settings.gradle.kts`. A module in neither list has no
compiled output for `verifyFloors` to check and no adapter in the shaded jar for `verifyNmsBundles`
to find, and both fail.

`reobfVersions` are the modules whose paperweight output is reobfuscated back to Spigot mappings;
`:core` consumes their `reobfJar`. Everything else is consumed from its plain `jar`.

**"Plain" does not mean "no paperweight".** From Paper 1.20.5 onward a module can decline
reobfuscation and ship Mojang-mapped, by setting
`paperweight.reobfArtifactConfiguration = ReobfArtifactConfiguration.MOJANG_PRODUCTION`. That forfeits
Spigot compatibility and works natively on Paper. Those modules use paperweight and still appear in
`plainVersions`, alongside the modules that use no paperweight at all. The list to check is the one in
`core/build.gradle.kts`; the plugin block in a module's own build file tells you which kind it is.

`:core` takes these as **task outputs**, not as dependencies. An `implementation` dependency would put
each module on `:core`'s compile classpath, which was tolerable while every module shared one
toolchain and is impossible now: a low-floor consumer cannot resolve a high-floor producer. Taking the
jar sidesteps dependency resolution entirely, which is the correct model, because this is a packaging
relationship and not a compilation one. It is also why `:core` compiles against none of the version
modules and cannot accidentally name one.

## The modules that are not Minecraft versions

`worlds6` and `worlds7` are named for WorldEdit and WorldGuard major versions, not Minecraft
versions, and are selected from the installed plugin's version string. They carry floors for the same
reason everything else does: one of the WorldGuard artifacts is entirely modern bytecode, so naming
its classes statically would break an old server whether or not WorldGuard is installed on it.
