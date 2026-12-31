# Architecture — `blood26javac` Pure-Blood JDK 26 Toolchain (`v26.4.0`)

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

`blood26javac.exe`, `blood26java.exe`, `blood26jar.exe`, and `blood26javap.exe` run as standalone Windows x64 executables with zero dependency on `java.exe` for compilation, JAR archiving, classfile inspection, and general Java 26 / Fabric bytecode execution (`45/45` workspace integration and unit tests passing, covering collections/`Deque`/`SequencedCollection`, custom SAM lambdas, JEP 441 `SwitchBootstraps`, full reflection, `StackWalker`, `MethodHandles`, regex, arbitrary-precision `BigInteger`, full `Stream` pipelines, `CompletableFuture`, `ReentrantLock`, `AtomicReferenceArray`, `ThreadLocal`, `WeakReference`, `Duration`/`Instant`/`ZonedDateTime`/`Date`, `ManagementFactory`/`MemoryMXBean`, NIO `ByteBuffer`/ZipFS/`FileStore`, `ResourceBundle`, `StringWriter`/`PrintWriter`, ZIP/CRC-32, SHA-256/384/512, dynamic `ClassLoader`/`URLClassLoader`, `System.loadLibrary`).
With all 49 real Minecraft `26.4.1` server JARs on `-cp`, pure-Blood `blood26java.exe` executes `FabricServerLauncher nogui` (`fabric-loader-0.20.1`) completely through Sat4j dependency solving, SpongePowered Mixin `0.8.7` (`Service=Knot/Fabric`), Apache Log4j2 (`StackWalker`), SLF4J, Mojang `LogUtils`, `SharedConstants.<clinit>` (Netty `ResourceLeakDetector`, `BrigadierExceptions`, `ComponentSerialization`, DFU `Codec.recursive()`, Guava `Suppliers.memoize()`), `DetectedVersion.tryDetectVersion()` (Gson parsing `version.json` `26.4.1`, `world_version=5141`, `protocol_version=779`), JOptSimple CLI parsing, `CrashReport.preload()`, and into `Bootstrap.bootStrap()` → `ResourceKey.<clinit>` (`MapMakerInternalMap` + `AtomicReferenceArray`) → `Registries.<clinit>` → `BuiltInRegistries.<clinit>` → `MappedRegistry.<init>` → `net.minecraft.util.Util.<clinit>(Util.java:125)`.
Full 3D Vanilla Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop additionally require the remaining OpenJDK `java.base` surface (`HexFormat`, `Unsafe`, `MethodHandleNatives`), Netty `Selector`/socket event loops, and LWJGL3/OpenGL/OpenAL JNI bindings, which remain outside `v26.4.0`.
