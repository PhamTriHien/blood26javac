# blood26javac

A native **Blood 0.0.26** standalone JDK 26 toolchain mirroring OpenJDK 26 (`openjdk/jdk26u`, reference commit `baf63fbe`), structured as an acyclic **18-package Blood workspace** producing 4 native Windows x64 binaries with zero stock `java.exe` dependency:

- `blood26javac.exe` — Java 26 compiler (`javac.*`, `@argfile`, Gradle/Loom CLI flags, `--run --vm blood|hotspot`)
- `blood26java.exe` — Pure-Blood JVM runtime (`vm.native`, `vm.runtime`, `vm.exec`, `vm.main`)
- `blood26jar.exe` — Pure-Blood JAR archiver (`--create`, `--list`, `--extract`, `-e`, `-C`, DEFLATE + IEEE CRC-32)
- `blood26javap.exe` — Pure-Blood classfile disassembler (`-v`, `-c`, `-p`, `-cp`)

## Workspace Architecture (18 Packages — `v26.8.0`)

| Group | Packages | Highlights |
|---|---|---|
| Compiler (`javac.*`) | `util`, `code`, `tree`, `parser`, `file`, `jvm`, `comp`, `model`, `processing`, `api`, `main` | JLS §3.3, JLS §6.3.1/§6.3.2.2 pattern-binding flow scoping across `\|\|`/`&&`/`!` guard clauses, JLS §9.3 interface/annotation `public static final` field synthesis, BFS ancestor traversal for generic bridge methods, JEP 456/511/512/513/530, ZIP64 + Central Directory CRC-32 + `ct.sym` + MR-JAR, `ClassReader`/`ClassWriter`, `StackMapTable` LUB, `OP_WIDE`, TWR `addSuppressed`, `Synchronized`, `multianewarray`, multi-dim array initializers, compound assigns on narrow/boxed types, `@argfile`, in-process `--run --vm blood` |
| Native Bridge | `vm.native` | Real Windows `kernel32.dll` `LoadLibraryA`/`GetProcAddress`/`FreeLibrary`, W^X executable code pages (`VirtualAlloc` `PAGE_READWRITE` → `VirtualProtect` `PAGE_EXECUTE_READ` → `FlushInstructionCache`), raw off-heap pointer read/write helpers (`i16`/`i32`/`i64`/`f32`/`f64`/`mem_zero`/`mem_copy`), and `@indirect` Windows x64 C-ABI function-pointer trampolines up to 12 args + `XMM0..XMM3` `float`/`double` (`Call`) |
| JVM Runtime | `vm.runtime` | `JvmVal`, `VmHeap` (Mark-Sweep GC with `gc_inhibit_depth`/`native_roots` safepoints + active GC across reflective `Method.invoke` and functional `forEach`/`invoke_functional`, JLS §5.1.7 `interned_boxes` cache, off-heap `native_mem` & `native_addr`-backed direct `ByteBuffer`s, O(1) hash-bucketed `map_index`, re-entrant monitors + wait queues), `VmClassLoader` (`defineClass`, resource loading, JVMS §5.4.3.2 recursive interface static field lookup, `make_builtin_enum` `RoundingMode`, `SelectionKey`, `FileChannel`/`FileLock`, `NumberFormat`/`DecimalFormat`/`DecimalFormatSymbols`, `ServerSocket`/`Socket`, `org.lwjgl.system.*`/`opengl.GL11`/`openal.{ALC10,AL10}`, `LinkageError` hierarchy, 235+ builtins), structural `verify_method_code`/`verify_class_bytes` bytecode verifier |
| JVM Execution | `vm.exec` | Tier-2 native W^X x86-64 + SSE2 + Switch + Primitive-Array JIT compiler (`JitEngine`, Pass-1 abstract stack-width tracker for `pop2`/`dup2`/`dup*_x*`, hardware SSE2 `float`/`double` arithmetic/conversions/NaN comparisons with `0x80000000`/`INT64_MIN` bailout exactness, `tableswitch`/`lookupswitch`, direct 1D primitive array `[I`/`[J`/`[F`/`[D`/`[B`/`[Z` descriptors with bounds-check bailout & dirty-only writeback; `3.87x` scalar compute speedup & `1.94x` end-to-end speedup on `87.26M`-bytecode SSE2 `double[]` + `tableswitch` kernel), 236-slot W^X `JNIEnv*` vtable (`GetVersion` `0x001A0000`, `ExceptionCheck`, `IsSameObject`, `NewGlobalRef`/`DeleteGlobalRef`) + full LWJGL 3 (`JNI`, `MemoryStack`, direct `MemoryUtil` `ByteBuffer`, `windows.{WinBase,User32,GDI32}`, `opengl.GL11`, `openal.{ALC10,AL10}`) native DLL execution (`opengl32.dll` WGL OpenGL 4.6, `OpenAL.dll` OpenAL Soft 1.25.2, `SDL3.dll` 3.4.14, `user32.dll`, `gdi32.dll`, `kernel32.dll`), real OS non-blocking NIO `Selector`/`WSAPoll` & TCP socket stack, polymorphic functional method-reference dispatch (`Runnable::run` → `LambdaClosure`, `ArrayList::clear`, `Enum::ordinal`), `std.tasks.PoolTasks` multi-core `Arrays.parallelSort` (`int[]`/`long[]`/`double[]`/`float[]`) + `Arrays.parallelPrefix` + parallel `IntStream`/`LongStream`/`DoubleStream` `sum()` + `ForkJoinPool`/`ExecutorService`, `NumberFormat`/`DecimalFormat`, `FileChannel`/`FileLock`, full `invokedynamic`, Java 25 `ScopedValue` (JEP 506), `Unsafe`, `VarHandle`/`MethodHandles` |
| CLI & Tools | `vm.main`, `vm.tools` | HotSpot drop-in flags (`-cp`, `-jar`, `-Dkey=val`, `-Xverify:all|none`, `-Xmx`/`-Xms` scaled step budget `4M/MB`, `-ea`/`-da`, `--enable-preview`, `--gc-threshold`, `--gc-stats`, `--jit-threshold`, `--no-jit`), `blood26jar.exe`, `blood26javap.exe` (`55/55` workspace tests passing) |

## Live Minecraft Fabric 26.4.1 & Hardware WGL OpenGL / OpenAL / SDL3 Milestone

On pure-Blood `blood26java.exe` (zero `java.exe`) with **all 49 real server JARs** on `-cp` (`fabric-loader-0.20.1.jar`, 5x OW2 ASM `9.10.1`, `sponge-mixin-0.17.5+mixin.0.8.7.jar`, all 41 Minecraft `26.4.1` server library JARs including Log4j2, SLF4J, Guava, FastUtil, Gson, Brigadier, DataFixerUpper, JOptSimple, Netty, and `server-26.4.1.jar`), launching `net.fabricmc.loader.impl.launch.server.FabricServerLauncher nogui` (`-Xmx1g --gc-stats`) executes **3,322,439,277 JVM instructions (`3.322B` bytecodes, `17,933,116` heap allocations, `33` active Mark-Sweep GC cycles, `37` Tier-2 native x86-64/SSE2 JIT-compiled methods, `2,066,939` native JIT calls in `411.51s` — up to `37%` faster wall-clock vs the prior baseline's `560.81s`)** completely through:

1. Fabric Loader `LibClassifier`, ZipFS manifest discovery, `ModDiscoverer` (full `ZipInputStream` + CRC-32/size scanning across 60+ nested JiJ JARs in `fabric-api-0.170.1+26.4.1.jar` + `javac26-mc-probe-1.0.0.jar`), Sat4j `ModSolver` (`BigInteger`), `FabricLoaderImpl.load()`, and `FabricMixinBootstrap` (`Service=Knot/Fabric`)
2. Apache Log4j2, SLF4J, Mojang `LogUtils`, `SharedConstants.<clinit>`, `DetectedVersion.tryDetectVersion()` (`26.4.1`, `world_version=5141`, `protocol_version=779`), JOptSimple CLI parsing, and `CrashReport.preload()`
3. **100% of `net.minecraft.util.Util.<clinit>`**, **100% of `BuiltInRegistries.<clinit>` (all 100+ vanilla registries)**, **100% of `BlockStateProperties.<clinit>`**, **100% of `FireBlock.<clinit>`**, and **100% of `Fluids.<clinit>`**
4. **100% of `Blocks.<clinit>` (all ~1,311 vanilla blocks, `VoxelShape`/`BitSet`, `SolidDebugger` `ScopedValue`, `BlockStateBase.initCache()`, Guava `LocalCache` `AccessQueue`)**
5. **100% of `DataComponents.<clinit>`, `CustomData.<clinit>`, `TagParser.<clinit>`, `SnbtGrammar.<clinit>`, `Items.<clinit>`, and `EntityTypes.<clinit>`**
6. **100% of `DataFixers.<clinit>` (all 400+ Mojang DFU schemas including `V99`, `TaggedChoice`, `StatsCounterFix.<clinit>`)**, advancing through **`Bootstrap.bootStrap()` → `BuiltInRegistries.bootStrap()` → `BuiltinRegistryBuilder.bootStrap()`**, populating **`minecraft:game_event`**, **`StatFormatter.<clinit>`**, **`Stats.<clinit>`**, and nearly all 100+ vanilla registries all the way into Minecraft 26.4's JSON-RPC Management Server registry **`net.minecraft.server.jsonrpc.IncomingRpcMethods.bootstrap(IncomingRpcMethods.java:19)` → `IncomingRpcMethods.registerAllowListService(IncomingRpcMethods.java:45)` → `net.minecraft.server.jsonrpc.api.Schema.<clinit>(Schema.java:83)`**
7. **Live Hardware WGL OpenGL 4.6 + OpenAL Soft 1.25.2 + SDL3 3.4.14 Execution**: Pure-Blood `blood26java.exe` creates a real Win32 window + GDI pixel format + WGL hardware OpenGL context (`ATI Technologies Inc. | AMD Radeon(TM) Graphics | 4.6.0 Compatibility Profile Context 24.10.20.01.240627 | err=0`), opens a live audio device/context on `OpenAL.dll` (`OpenAL Community | OpenAL Soft | 1.1 ALSOFT 1.25.2 | err=0`), and queries `SDL3.dll` (`3.4.14/Windows/drivers=3(windows)`) with `JNI_VER=0x1a0000`.

Full 3D Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop still require resolving `net.minecraft.server.jsonrpc.api.Schema.<clinit>` (`Schema.ofRef`) → `DedicatedServer` world load & tick loop, 1:1 preemptive OS threads for arbitrary Java `Thread` instances beyond cooperative stepping + `PoolTasks`, an optimizing JIT covering general object fields/virtual calls/inlining, and full OpenGL 3.3+ extension/GLSL shader/GLFW-SDL3 game-loop bindings.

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
