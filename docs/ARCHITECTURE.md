# Architecture — `blood26javac` Pure-Blood JDK 26 Toolchain (`v26.5.0`)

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

`blood26javac.exe`, `blood26java.exe`, `blood26jar.exe`, and `blood26javap.exe` run as standalone Windows x64 executables with zero dependency on `java.exe` for compilation, JAR archiving, classfile inspection, and general Java 26 / Fabric bytecode execution (`46/46` workspace integration and unit tests passing, covering `HexFormat`, `Integer`/`Long` bit-ops, `Math.clamp`, collections/`Deque`/`SequencedCollection`, O(1) hash-bucketed `HashMap`/`IdentityHashMap`, structural `List`/`Set`/`Map` equality & hashing, non-builtin `AbstractList`/`AbstractCollection`/`AbstractMap` & default interface methods, custom SAM lambdas with default overloads, JEP 441 `SwitchBootstraps`, full reflection, `StackWalker`, `MethodHandles`, regex, arbitrary-precision `BigInteger`, primitive & reference `Stream`/`Collector.of`/`mapMulti` pipelines, `CompletableFuture`, `ReentrantLock`, `AtomicReferenceArray`, `ThreadLocal`, `WeakReference`, `Duration`/`Instant`/`ZonedDateTime`/`Date`, `ManagementFactory`/`MemoryMXBean`, NIO `ByteBuffer`/ZipFS/`ZipInputStream`/`JarInputStream`/`FileStore`, `ResourceBundle`, `StringWriter`/`PrintWriter`/`PrintStream`, ZIP/CRC-32, MD5/SHA-256/384/512, RFC 4122 v3/v4 `UUID`, dynamic `ClassLoader`/`URLClassLoader`, `System.loadLibrary`).
With all 49 real Minecraft `26.4.1` server JARs on `-cp` (including modded `fabric-api-0.170.1+26.4.1.jar` with 60+ nested JiJ modules + `javac26-mc-probe-1.0.0.jar`), pure-Blood `blood26java.exe` executes `FabricServerLauncher nogui` (`fabric-loader-0.20.1`) over `20.2M–20.4M` JVM bytecodes (`>104,900` allocations in ~`3.35s`) completely through `ModDiscoverer`, Sat4j dependency solving, SpongePowered Mixin `0.8.7` (`Service=Knot/Fabric`), Apache Log4j2 (`StackWalker`), SLF4J, Mojang `LogUtils`, `SharedConstants.<clinit>`, `DetectedVersion.tryDetectVersion()` (`26.4.1`, `world_version=5141`, `protocol_version=779`), JOptSimple CLI parsing, `CrashReport.preload()`, 100% of `net.minecraft.util.Util.<clinit>`, 100% of `BuiltInRegistries.<clinit>` (all 100+ vanilla registries), 100% of `BlockStateProperties.<clinit>` and `FireBlock.<clinit>`, and into `Bootstrap.bootStrap()` → `FireBlock.bootStrap()` → `Blocks.<clinit>` (`AirBlock`) → `Fluids.<clinit>` (`WaterFluid` / `StateDefinition`).
Full 3D Vanilla Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop additionally require the remaining OpenJDK `java.base` surface (`sun.misc.Unsafe`, `MethodHandleNatives`, full Guava/FastUtil custom collection view parity across all ~1,100 `Blocks` & `Items`), Netty `Selector`/socket event loops, and LWJGL3/OpenGL/OpenAL JNI bindings, which remain outside `v26.5.0`.
