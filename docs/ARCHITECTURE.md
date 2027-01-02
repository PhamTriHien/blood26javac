# Architecture — `blood26javac` Pure-Blood JDK 26 Toolchain (`v26.8.0`)

## 18-Package Acyclic Workspace DAG

```text
                      javac.util
                    ╱     │     ╲
           javac.code  vm.native  (FFI: kernel32.dll, W^X JIT pages, 12-arg + XMM @indirect)
          ╱    │    ╲      │
  javac.tree file   jvm    │
    ╱    ╲     │     │     │
parser  model  │     │     │
   │      │    │     │     │
   │  processing     │     │
   │      │    │     │     │
   └────► javac.comp ◄─────┘
              │
          javac.api  (CompilationTask, Multi-Round APT, SourceLauncher)
              │
  javac.{file,code,jvm} ──► vm.runtime (Heap, Mark-Sweep GC, Direct ByteBuffer, Loader, Verifier)
              │                 │
              │             vm.exec    (Tier-2 x86-64/SSE2/Array/Switch JIT, 236-slot JNIEnv + LWJGL3/WGL/OpenAL,
              │                 │       WSAPoll NIO Selector/TCP, FileChannel, NumberFormat, PoolTasks)
              │            ╱    │
              ▼           ▼     ▼
          javac.main   vm.main  vm.tools
       (blood26javac) (blood26java) (blood26jar, blood26javap)
```

## Runtime Execution Boundary

`blood26javac.exe`, `blood26java.exe`, `blood26jar.exe`, and `blood26javap.exe` run as standalone Windows x64 executables with zero dependency on `java.exe` for compilation, JAR archiving, classfile inspection, and general Java 26 / Fabric bytecode execution (`55/55` workspace integration and unit tests passing, covering Tier-2 native W^X x86-64 + SSE2 `float`/`double` + 1D primitive array + `tableswitch`/`lookupswitch` + `pop2`/`dup2` JIT compilation with `/0`, `#DE`, NaN/Inf, and unsigned array bounds-check bailouts, 236-slot W^X `JNIEnv*` vtable + LWJGL 3 `JNI`/`MemoryStack`/direct `MemoryUtil` `ByteBuffer`/`windows.{WinBase,User32,GDI32}`/`opengl.GL11`/`openal.{ALC10,AL10}` native C-ABI calls, real OS `WSAPoll` non-blocking NIO `Selector`/`ServerSocketChannel`/`SocketChannel` + multi-threaded `ServerSocket`/`Socket`, `FileChannel`/`FileLock`, `NumberFormat`/`DecimalFormat`/`DecimalFormatSymbols`, polymorphic functional method-reference dispatch (`Runnable::run`, `ArrayList::clear`, `Enum::ordinal`), `std.tasks.PoolTasks` multi-core `Arrays.parallelSort` (`int[]`/`long[]`/`double[]`/`float[]`) + `Arrays.parallelPrefix` + parallel primitive stream `sum()` + `ForkJoinPool`/`ExecutorService`, Java 25 `ScopedValue` (JEP 506), `Unsafe`, `VarHandle`/`MethodHandles`, `RoundingMode` builtin enum, active Mark-Sweep GC across reflective `Method.invoke` and functional `forEach`, O(1) indexed `HashMap`, `ZipInputStream`/`JarInputStream`, RFC 4122 v3/v4 `UUID`, and dynamic `ClassLoader`/`URLClassLoader`).
With all 49 real Minecraft `26.4.1` server JARs on `-cp`, pure-Blood `blood26java.exe` executes `FabricServerLauncher nogui` (`fabric-loader-0.20.1`, `-Xmx1g --gc-stats`) across **`3,322,439,277` JVM bytecodes (`3.322B`, `17,933,116` heap allocations, `33` active Mark-Sweep GC cycles, `37` Tier-2 native x86-64/SSE2 JIT-compiled methods, `2,066,939` native JIT calls in `411.51s`)** completely through `ModDiscoverer`, Sat4j dependency solving, SpongePowered Mixin `0.8.7`, Log4j2/SLF4J, `SharedConstants.<clinit>`, `DetectedVersion`, `Util.<clinit>`, `BuiltInRegistries.<clinit>`, `BlockStateProperties.<clinit>`, `FireBlock.<clinit>`, `Fluids.<clinit>`, `Blocks.<clinit>`, `DataComponents.<clinit>`, `Items.<clinit>`, `EntityTypes.<clinit>`, **100% of `DataFixers.<clinit>` (all 400+ DFU schemas including `V99`, `TaggedChoice`, `StatsCounterFix.<clinit>`)**, **`Bootstrap.bootStrap()` → `BuiltInRegistries.bootStrap()` → `BuiltinRegistryBuilder.bootStrap()`** (populating **`minecraft:game_event`**, **`StatFormatter.<clinit>`**, **`Stats.<clinit>`**, and nearly all 100+ vanilla registries into **`net.minecraft.server.jsonrpc.IncomingRpcMethods.bootstrap()` / `Schema.<clinit>`**), while also creating real hardware WGL OpenGL 4.6 (`AMD Radeon(TM) Graphics`, `err=0`) and OpenAL Soft `1.25.2` (`err=0`) contexts plus `SDL3.dll` (`3.4.14`).
Full 3D Vanilla Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop additionally require resolving `net.minecraft.server.jsonrpc.api.Schema.<clinit>` (`Schema.ofRef`) → `DedicatedServer` world load & tick loop, 1:1 preemptive OS threads for arbitrary Java `Thread` instances beyond cooperative stepping + `PoolTasks`, an optimizing JIT covering general object fields/virtual calls/inlining, and full OpenGL 3.3+ extension/GLSL shader/GLFW-SDL3 game-loop bindings, which remain outside `v26.8.0`.
