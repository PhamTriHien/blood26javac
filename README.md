# blood26javac

A native **Blood 0.0.26** standalone JDK 26 toolchain mirroring OpenJDK 26 (`openjdk/jdk26u`, reference commit `baf63fbe`), structured as an acyclic **18-package Blood workspace** producing 4 native Windows x64 binaries with zero stock `java.exe` dependency:

- `blood26javac.exe` — Java 26 compiler (`javac.*`, `@argfile`, Gradle/Loom CLI flags, `--run --vm blood|hotspot`)
- `blood26java.exe` — Pure-Blood JVM runtime (`vm.native`, `vm.runtime`, `vm.exec`, `vm.main`)
- `blood26jar.exe` — Pure-Blood JAR archiver (`--create`, `--list`, `--extract`, `-e`, `-C`, DEFLATE + IEEE CRC-32)
- `blood26javap.exe` — Pure-Blood classfile disassembler (`-v`, `-c`, `-p`, `-cp`)

## Workspace Architecture (18 Packages — `v26.5.0`)

| Group | Packages | Highlights |
|---|---|---|
| Compiler (`javac.*`) | `util`, `code`, `tree`, `parser`, `file`, `jvm`, `comp`, `model`, `processing`, `api`, `main` | JLS §3.3, JLS §6.3.1/§6.3.2.2 pattern-binding flow scoping across `\|\|`/`&&`/`!` guard clauses, JEP 456/511/512/513/530, ZIP64 + Central Directory CRC-32 + `ct.sym` + MR-JAR, `ClassReader`/`ClassWriter`, `StackMapTable` LUB, `OP_WIDE`, TWR `addSuppressed`, `Synchronized`, `multianewarray`, multi-dim array initializers, compound assigns on narrow/boxed types, `@argfile`, in-process `--run --vm blood` |
| Native Bridge | `vm.native` | Real Windows `kernel32.dll` `LoadLibraryA`/`GetProcAddress`/`FreeLibrary` FFI registry (`NativeLibraryRegistry`) |
| JVM Runtime | `vm.runtime` | `JvmVal`, `VmHeap` (Mark-Sweep GC tracing objects/arrays/closures/maps/causes/atomics, O(1) hash-bucketed `map_index`, re-entrant monitors + wait queues), `VmClassLoader` (`defineClass`, resource loading, 185+ `java.base`/`java.management`/`java.sql` builtins with full Java SE `ReflectiveOperationException`/`LinkageError`/`SequencedCollection` hierarchy), structural `verify_method_code`/`verify_class_bytes` bytecode verifier |
| JVM Execution | `vm.exec` | Cooperative round-robin multi-threaded interpreter (`VmThread`, `wait`/`notify`/`notifyAll`, `sleep`/`join`/`yield`), full `invokedynamic` (`StringConcatFactory`, `ObjectMethods`, `LambdaMetafactory` with JVMS §5.4.3.4 SAM default-overload preservation & primitive/reference boxing adaptation, JEP 441 `SwitchBootstraps`), JVMS §5.4.3.1 class loading on `ldc`/`checkcast`/`instanceof`, non-builtin `AbstractList`/`AbstractCollection`/`AbstractMap` & Java 8–26 default interface method dispatch, modularized `natives_lang.blood`, `natives_util.blood`, `natives_regex.blood`, and `natives_math.blood` (full reflection, `StackWalker`, `MethodHandles`, `Math.clamp`, full `Integer`/`Long` bit-twiddling, `HexFormat`, `BigInteger`, `String`/`CharSequence`, regex, O(1) indexed `HashMap`/`IdentityHashMap`, structural `List`/`Set`/`Map` equality & hashing, `EnumSet`, `TreeMap`, primitive & reference `Stream`/`Collector.of`/`mapMulti`, `CompletableFuture`, `ReentrantLock`/`ReentrantReadWriteLock`, `AtomicReferenceArray`, `ThreadLocal`, `WeakReference`, `Duration`/`Instant`/`ZonedDateTime`/`Date`, `ManagementFactory`/`MemoryMXBean`, `File`/`Files`/`Paths`/ZipFS/`ZipInputStream`/`JarInputStream`/`FileStore`, `ServiceLoader`, `ResourceBundle`, `Timer`, RFC 4122 v3 MD5 `UUID`) |
| CLI & Tools | `vm.main`, `vm.tools` | HotSpot drop-in flags (`-cp`, `-jar`, `-Dkey=val`, `-Xverify:all|none`, `-Xmx`/`-Xms` scaled step budget, `-ea`/`-da`, `--enable-preview`, `--gc-threshold`, `--gc-stats`), `blood26jar.exe`, `blood26javap.exe` (`46/46` workspace tests passing) |

## Live Minecraft Fabric 26.4.1 Execution Milestone

On pure-Blood `blood26java.exe` (zero `java.exe`) with **all 49 real server JARs** on `-cp` (`fabric-loader-0.20.1.jar`, 5x OW2 ASM `9.10.1`, `sponge-mixin-0.17.5+mixin.0.8.7.jar`, all 41 Minecraft `26.4.1` server library JARs including Log4j2, SLF4J, Guava, FastUtil, Gson, Brigadier, DataFixerUpper, JOptSimple, Netty, and `server-26.4.1.jar`), launching `net.fabricmc.loader.impl.launch.server.FabricServerLauncher nogui` executes over **20.2M–20.4M JVM instructions** (`>104,900` heap allocations in ~`3.35s`, `>6.0M` JVM ops/sec) completely through:

1. Fabric Loader `LibClassifier`, ZipFS manifest discovery, `ModDiscoverer` (including full `ZipInputStream` + CRC-32/size scanning across 60+ nested JiJ JARs in `fabric-api-0.170.1+26.4.1.jar` + `javac26-mc-probe-1.0.0.jar`), Sat4j `ModSolver` (`BigInteger`), `FabricLoaderImpl.load()`, and `FabricMixinBootstrap` (`Service=Knot/Fabric`)
2. Apache Log4j2 (`Level`, `StatusLogger`, Java 9 MR-JAR `StackLocator` via `StackWalker`, `ProviderUtil`), SLF4J, and Mojang `LogUtils`
3. `net.minecraft.server.Main.<clinit>` and `SharedConstants.<clinit>` (Netty `ResourceLeakDetector`, `Duration`, `BrigadierExceptions`, `ComponentSerialization`, Mojang DFU `Codec.recursive()`, Guava `Suppliers.memoize()`)
4. `SharedConstants.tryDetectVersion()` → `DetectedVersion.tryDetectVersion()` (Gson reflection + `LinkedTreeMap` + `ZonedDateTime` parsing `version.json` for `26.4.1`, `world_version=5141`, `protocol_version=779`, `pack_version` `104.0`/`129.0`)
5. `net.minecraft.server.Main.main` → `joptsimple.OptionParser` (all 17 CLI options + `nogui`), `MemoryReserve.allocate()`, `CrashReport.preload()` (`SystemReport`, `MemoryMXBean`, `FileStore`), **100% of `net.minecraft.util.Util.<clinit>`**, **100% of `BuiltInRegistries.<clinit>` (all 100+ vanilla registries)**, **100% of `BlockStateProperties.<clinit>` and `FireBlock.<clinit>`**, and into **`Bootstrap.bootStrap()` → `FireBlock.bootStrap()` → `Blocks.<clinit>` (`AirBlock`) → `Fluids.<clinit>` (`WaterFluid` / `StateDefinition`)**

Full 3D Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop still require the remaining OpenJDK `java.base` surface (`sun.misc.Unsafe`, `MethodHandleNatives`, full Guava/FastUtil custom collection view parity across all ~1,100 `Blocks` & `Items`), Netty `Selector`/socket event loops, and LWJGL3/OpenGL/OpenAL JNI bindings.

See [docs/PORT_MAP.md](docs/PORT_MAP.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details.

## Build, Test & Usage

```powershell
blood check --all-errors
blood lint
blood test
blood build javac.main.main -o blood26javac.exe
blood build vm.main.main -o blood26java.exe
blood build vm.jar.main -o blood26jar.exe
blood build vm.javap.main -o blood26javap.exe

# Compile with @argfile, package into a JAR, inspect, and execute purely on Blood
.\blood26javac.exe @args.txt
.\blood26jar.exe --create --file app.jar --main-class App -C out .
.\blood26javap.exe -v -cp app.jar App
.\blood26java.exe -Xverify:all -ea -Dapp.mode=prod --gc-stats -jar app.jar

# Or compile and run in-process with zero external JDK process
.\blood26javac.exe --run --vm blood App.java
```
