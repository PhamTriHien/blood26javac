# blood26javac

A native **Blood 0.0.26** standalone JDK 26 toolchain mirroring OpenJDK 26 (`openjdk/jdk26u`, reference commit `baf63fbe`), structured as an acyclic **18-package Blood workspace** producing 4 native Windows x64 binaries with zero stock `java.exe` dependency:

- `blood26javac.exe` — Java 26 compiler (`javac.*`, `@argfile`, Gradle/Loom CLI flags, `--run --vm blood|hotspot`)
- `blood26java.exe` — Pure-Blood JVM runtime (`vm.native`, `vm.runtime`, `vm.exec`, `vm.main`)
- `blood26jar.exe` — Pure-Blood JAR archiver (`--create`, `--list`, `--extract`, `-e`, `-C`, DEFLATE + IEEE CRC-32)
- `blood26javap.exe` — Pure-Blood classfile disassembler (`-v`, `-c`, `-p`, `-cp`)

## Workspace Architecture (18 Packages — `v26.7.0`)

| Group | Packages | Highlights |
|---|---|---|
| Compiler (`javac.*`) | `util`, `code`, `tree`, `parser`, `file`, `jvm`, `comp`, `model`, `processing`, `api`, `main` | JLS §3.3, JLS §6.3.1/§6.3.2.2 pattern-binding flow scoping across `\|\|`/`&&`/`!` guard clauses, JLS §9.3 interface/annotation `public static final` field synthesis, BFS ancestor traversal for generic bridge methods, JEP 456/511/512/513/530, ZIP64 + Central Directory CRC-32 + `ct.sym` + MR-JAR, `ClassReader`/`ClassWriter`, `StackMapTable` LUB, `OP_WIDE`, TWR `addSuppressed`, `Synchronized`, `multianewarray`, multi-dim array initializers, compound assigns on narrow/boxed types, `@argfile`, in-process `--run --vm blood` |
| Native Bridge | `vm.native` | Real Windows `kernel32.dll` `LoadLibraryA`/`GetProcAddress`/`FreeLibrary`, W^X executable code pages (`VirtualAlloc` `PAGE_READWRITE` → `VirtualProtect` `PAGE_EXECUTE_READ` → `FlushInstructionCache`), raw off-heap pointer read/write helpers, and `@indirect` Windows x64 C-ABI function-pointer trampolines (`Call`) |
| JVM Runtime | `vm.runtime` | `JvmVal`, `VmHeap` (Mark-Sweep GC with `gc_inhibit_depth`/`native_roots` safepoints + active GC across reflective `Method.invoke`, JLS §5.1.7 `interned_boxes` cache, off-heap `native_mem`, O(1) hash-bucketed `map_index`, re-entrant monitors + wait queues), `VmClassLoader` (`defineClass`, resource loading, JVMS §5.4.3.2 recursive interface static field lookup, `make_builtin_enum` `RoundingMode`, `SelectionKey`, `ServerSocket`/`Socket`, `org.lwjgl.system.*`, `LinkageError` hierarchy, 225+ builtins), structural `verify_method_code`/`verify_class_bytes` bytecode verifier |
| JVM Execution | `vm.exec` | Native W^X x86-64 baseline JIT compiler (`JitEngine`, 2-pass Windows x64 codegen with `/0` bailout & `INT_MIN`/`LONG_MIN / -1` guards; `3.87x` end-to-end speedup on `236.36M`-bytecode compute kernel), real JNI symbol mangling + `JNIEnv*` vtable (`GetVersion` `0x001A0000`) + direct LWJGL 3 (`JNI`, `MemoryUtil`, `windows.WinBase`) native DLL execution (`SDL3.dll`, `OpenAL.dll`, `opengl32.dll`, `kernel32.dll`), real OS non-blocking NIO `Selector`/`WSAPoll` & TCP socket stack (`ServerSocketChannel`, `SocketChannel`, `Selector`, `SelectionKey`, `ServerSocket`, `Socket`), `std.tasks.PoolTasks` multi-core `Arrays.parallelSort` + real host `availableProcessors()`, full `invokedynamic` (`StringConcatFactory`, `ObjectMethods`, `LambdaMetafactory`, JEP 441 `SwitchBootstraps`), Java 25 `ScopedValue` (JEP 506), `Unsafe`, `VarHandle`/`MethodHandles`, full `OptionalInt`/`OptionalLong`/`OptionalDouble` & primitive `IntStream`/`LongStream`/`DoubleStream` reductions |
| CLI & Tools | `vm.main`, `vm.tools` | HotSpot drop-in flags (`-cp`, `-jar`, `-Dkey=val`, `-Xverify:all|none`, `-Xmx`/`-Xms` scaled step budget `4M/MB`, `-ea`/`-da`, `--enable-preview`, `--gc-threshold`, `--gc-stats`, `--jit-threshold`, `--no-jit`), `blood26jar.exe`, `blood26javap.exe` (`51/51` workspace tests passing) |

## Live Minecraft Fabric 26.4.1 Execution Milestone

On pure-Blood `blood26java.exe` (zero `java.exe`) with **all 49 real server JARs** on `-cp` (`fabric-loader-0.20.1.jar`, 5x OW2 ASM `9.10.1`, `sponge-mixin-0.17.5+mixin.0.8.7.jar`, all 41 Minecraft `26.4.1` server library JARs including Log4j2, SLF4J, Guava, FastUtil, Gson, Brigadier, DataFixerUpper, JOptSimple, Netty, and `server-26.4.1.jar`), launching `net.fabricmc.loader.impl.launch.server.FabricServerLauncher nogui` (`-Xmx1g --gc-stats`) executes **3,318,423,116 JVM instructions (`3.318B` bytecodes, `17,863,641` heap allocations, `21` active Mark-Sweep GC cycles, `35` native x86-64 JIT-compiled methods, `2,036,147` native x86-64 JIT calls in `560.81s`)** completely through:

1. Fabric Loader `LibClassifier`, ZipFS manifest discovery, `ModDiscoverer` (including full `ZipInputStream` + CRC-32/size scanning across 60+ nested JiJ JARs in `fabric-api-0.170.1+26.4.1.jar` + `javac26-mc-probe-1.0.0.jar`), Sat4j `ModSolver` (`BigInteger`), `FabricLoaderImpl.load()`, and `FabricMixinBootstrap` (`Service=Knot/Fabric`)
2. Apache Log4j2, SLF4J, Mojang `LogUtils`, `SharedConstants.<clinit>`, `DetectedVersion.tryDetectVersion()` (`26.4.1`, `world_version=5141`, `protocol_version=779`), JOptSimple CLI parsing, and `CrashReport.preload()`
3. **100% of `net.minecraft.util.Util.<clinit>`**, **100% of `BuiltInRegistries.<clinit>` (all 100+ vanilla registries)**, **100% of `BlockStateProperties.<clinit>`**, **100% of `FireBlock.<clinit>`**, and **100% of `Fluids.<clinit>`**
4. **100% of `Blocks.<clinit>` (all ~1,311 vanilla blocks, `VoxelShape`/`BitSet`, `SolidDebugger` `ScopedValue`, `BlockStateBase.initCache()`, Guava `LocalCache` `AccessQueue`)**
5. **100% of `DataComponents.<clinit>`, `CustomData.<clinit>`, `TagParser.<clinit>`, `SnbtGrammar.<clinit>`, `Items.<clinit>`, and `EntityTypes.<clinit>`**
6. **100% of `DataFixers.<clinit>` (all 400+ Mojang DFU schemas including `V99`, `TaggedChoice`, `StatsCounterFix.<clinit>`)**, advancing directly into **`net.minecraft.server.Bootstrap.bootStrap(Bootstrap.java:75)` → `BuiltInRegistries.bootStrap(BuiltInRegistries.java:283)` → `BuiltinRegistryBuilder.bootStrap(BuiltinRegistryBuilder.java:56)` → `BuiltinRegistryBuilder.validate(BuiltinRegistryBuilder.java:72)`** (halting at `Registry 'minecraft:game_event' was empty after loading`, caught cleanly by `Main.main`)
7. **Live Native Client DLL Execution**: Pure-Blood `blood26java.exe` dynamically loads and invokes Minecraft `26.4.1`'s real native `SDL3.dll` (`SDL_GetVersion` → `3.4.14 (3004014)`), `OpenAL.dll` (`alGetString`), `opengl32.dll` (`wglGetCurrentContext`), and `kernel32.dll` (`GetCurrentProcessId`) via `org.lwjgl.system.{JNI, MemoryUtil, windows.WinBase}`.

Full 3D Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop still require completing `BuiltInRegistries` `minecraft:game_event` population → `DedicatedServer` tick loop, 1:1 OS threading for arbitrary Java `Thread` instances beyond cooperative stepping + `PoolTasks`, an optimizing JIT covering object/array/floating-point/inline operations, and full GLFW/SDL3/OpenGL client rendering bindings.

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
