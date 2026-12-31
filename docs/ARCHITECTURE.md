# Architecture — `blood26javac` Pure-Blood JDK 26 Toolchain (`v26.6.0`)

## 18-Package Acyclic Workspace DAG

```text
                      javac.util
                    ╱     │     ╲
           javac.code  vm.native  (FFI: kernel32.dll)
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
              │             vm.exec    (Multi-Thread Interpreter, LambdaMetafactory,
              │                 │       natives_lang.blood, natives_util.blood)
              │            ╱    │
              ▼           ▼     ▼
          javac.main   vm.main  vm.tools
       (blood26javac) (blood26java) (blood26jar, blood26javap)
```

## Runtime Execution Boundary

`blood26javac.exe`, `blood26java.exe`, `blood26jar.exe`, and `blood26javap.exe` run as standalone Windows x64 executables with zero dependency on `java.exe` for compilation, JAR archiving, classfile inspection, and general Java 26 / Fabric bytecode execution (`47/47` workspace integration and unit tests passing, covering Java 25 `ScopedValue` (JEP 506), `sun.misc.Unsafe`/`jdk.internal.misc.Unsafe` with off-heap `native_mem`, `VarHandle`/`MethodHandles`, `Math.*Exact`/`floorDiv`/`ceilDiv`, JLS §5.1.7 boxed caching, JVMS §5.4.3.2 recursive interface static field lookup, JVMS §5.7 daemon thread exit, GC-safepoint `exec_native`/`invoke_functional`, `AbstractList`/`AbstractQueue`/`AbstractCollection`/`AbstractMap` delegation, full `BitSet`, `StreamSupport.{int,long,double}Stream` with non-builtin FastUtil `Spliterator`, `CountDownLatch`/`Semaphore`/`LockSupport`, `OutputStreamWriter`/`BufferedWriter` chaining, `InetSocketAddress`, `HexFormat`, O(1) indexed `HashMap`, primitive & reference `Stream`/`Collector.of`/`mapMulti`, `ZipInputStream`/`JarInputStream`, RFC 4122 v3/v4 `UUID`, and dynamic `ClassLoader`/`URLClassLoader`).
With all 49 real Minecraft `26.4.1` server JARs on `-cp`, pure-Blood `blood26java.exe` executes `FabricServerLauncher nogui` (`fabric-loader-0.20.1`) across **`1,676,991,281` JVM bytecodes (`1.677B`, `8,869,814` heap allocations, peaking at `10.03M` JVM ops/sec)** completely through `ModDiscoverer`, Sat4j dependency solving, SpongePowered Mixin `0.8.7`, Log4j2/SLF4J, `SharedConstants.<clinit>`, `DetectedVersion`, `Util.<clinit>`, `BuiltInRegistries.<clinit>`, `BlockStateProperties.<clinit>`, `FireBlock.<clinit>`, `Fluids.<clinit>`, **100% of `Blocks.<clinit>` (~1,311 vanilla blocks, `VoxelShape`/`BitSet`, `SolidDebugger` `ScopedValue`, `BlockStateBase.initCache()`, Guava `LocalCache` `AccessQueue`)**, **100% of `DataComponents.<clinit>`, `CustomData.<clinit>`, `TagParser.<clinit>`, `SnbtGrammar.<clinit>`**, `Items.<clinit>` (`Items.java:575`), and into **`EntityTypes.<clinit>` → `DataFixers.<clinit>` (`DataFixers.java:479`) → `V99.<init>` → `TaggedChoice.<init>`**.
Full 3D Vanilla Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop additionally require completing `DataFixers.<clinit>` (`OptionalInt` reductions) → `Bootstrap.bootStrap()` → `DedicatedServer`, OS-level multi-threading, Netty `Selector`/TCP socket event loops, a JIT compiler, and LWJGL3/OpenGL/OpenAL JNI bindings, which remain outside `v26.6.0`.
