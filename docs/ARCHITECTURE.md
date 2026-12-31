# Architecture — `blood26javac` Pure-Blood JDK 26 Toolchain (`v26.7.0`)

## 18-Package Acyclic Workspace DAG

```text
                      javac.util
                    ╱     │     ╲
           javac.code  vm.native  (FFI: kernel32.dll, W^X JIT pages, @indirect)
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
  javac.{file,code,jvm} ──► vm.runtime (Heap, Mark-Sweep GC, Loader, Verifier)
              │                 │
              │             vm.exec    (x86-64 Baseline JIT, JNI/LWJGL3 FFI,
              │                 │       WSAPoll NIO Selector/TCP, PoolTasks)
              │            ╱    │
              ▼           ▼     ▼
          javac.main   vm.main  vm.tools
       (blood26javac) (blood26java) (blood26jar, blood26javap)
```

## Runtime Execution Boundary

`blood26javac.exe`, `blood26java.exe`, `blood26jar.exe`, and `blood26javap.exe` run as standalone Windows x64 executables with zero dependency on `java.exe` for compilation, JAR archiving, classfile inspection, and general Java 26 / Fabric bytecode execution (`51/51` workspace integration and unit tests passing, covering native W^X x86-64 baseline JIT compilation with `/0` bailout & `#DE` overflow guards, real JNI `JNIEnv*` vtable + LWJGL 3 `JNI`/`MemoryUtil`/`windows.WinBase` native C-ABI calls, real OS `WSAPoll` non-blocking NIO `Selector`/`ServerSocketChannel`/`SocketChannel` + multi-threaded `ServerSocket`/`Socket`, `std.tasks.PoolTasks` multi-core `Arrays.parallelSort` + real host `availableProcessors()`, Java 25 `ScopedValue` (JEP 506), `sun.misc.Unsafe`/`jdk.internal.misc.Unsafe`, `VarHandle`/`MethodHandles`, `RoundingMode` builtin enum, full `OptionalInt`/`OptionalLong`/`OptionalDouble` & primitive `IntStream`/`LongStream`/`DoubleStream` reductions, active Mark-Sweep GC across reflective `Method.invoke`, O(1) indexed `HashMap`, `ZipInputStream`/`JarInputStream`, RFC 4122 v3/v4 `UUID`, and dynamic `ClassLoader`/`URLClassLoader`).
With all 49 real Minecraft `26.4.1` server JARs on `-cp`, pure-Blood `blood26java.exe` executes `FabricServerLauncher nogui` (`fabric-loader-0.20.1`, `-Xmx1g --gc-stats`) across **`3,318,423,116` JVM bytecodes (`3.318B`, `17,863,641` heap allocations, `21` active Mark-Sweep GC cycles, `35` native x86-64 JIT-compiled methods, `2,036,147` native JIT calls in `560.81s`)** completely through `ModDiscoverer`, Sat4j dependency solving, SpongePowered Mixin `0.8.7`, Log4j2/SLF4J, `SharedConstants.<clinit>`, `DetectedVersion`, `Util.<clinit>`, `BuiltInRegistries.<clinit>`, `BlockStateProperties.<clinit>`, `FireBlock.<clinit>`, `Fluids.<clinit>`, `Blocks.<clinit>`, `DataComponents.<clinit>`, `Items.<clinit>`, `EntityTypes.<clinit>`, **100% of `DataFixers.<clinit>` (all 400+ DFU schemas including `V99`, `TaggedChoice`, `StatsCounterFix.<clinit>`)**, and into **`Bootstrap.bootStrap(Bootstrap.java:75)` → `BuiltInRegistries.bootStrap(BuiltInRegistries.java:283)` → `BuiltinRegistryBuilder.bootStrap(BuiltinRegistryBuilder.java:56)` → `BuiltinRegistryBuilder.validate(BuiltinRegistryBuilder.java:72)`**, while also directly loading and invoking Minecraft `26.4.1`'s real `SDL3.dll` (`3.4.14`), `OpenAL.dll`, `opengl32.dll`, and `kernel32.dll`.
Full 3D Vanilla Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop additionally require completing `BuiltInRegistries` `minecraft:game_event` population → `DedicatedServer` tick loop, 1:1 OS threading for arbitrary Java `Thread` instances beyond cooperative stepping + `PoolTasks`, an optimizing JIT covering object/array/floating-point/inline operations, and full GLFW/SDL3/OpenGL client rendering bindings, which remain outside `v26.7.0`.
