# Architecture — `blood26javac` Pure-Blood JDK 26 Toolchain (`v26.3.0`)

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

`blood26javac.exe`, `blood26java.exe`, `blood26jar.exe`, and `blood26javap.exe` run as standalone Windows x64 executables with zero dependency on `java.exe` for compilation, JAR archiving, classfile inspection, and general Java 26 / Fabric bytecode execution (collections, lambdas, reflection, `MethodHandles`, regex, arbitrary-precision `BigInteger`, lazy `ServiceLoader`, threading, NIO `ByteBuffer`/ZipFS, `ResourceBundle`, `StringWriter`/`PrintWriter`, ZIP/CRC-32, SHA-256/384/512, dynamic `ClassLoader`/`URLClassLoader`, `System.loadLibrary`).
Pure-Blood `blood26java.exe` executes real `FabricServerLauncher` (`fabric-loader-0.20.1`) through Sat4j dependency solving, SpongePowered Mixin `0.8.7` (`Service=Knot/Fabric`), and into real Minecraft `26.4.1` `net.minecraft.server.Main` / `SharedConstants.<clinit>` (and with all 49 real server JARs, through real ZipFS manifest inspection and Log4j2 `Level.<clinit>` into `StatusLogger.<clinit>`).
Full 3D Vanilla Minecraft Client rendering (`26.4.1.jar`, 11,761 classes) and a live dedicated server tick loop additionally require the full OpenJDK `java.base` surface (`Properties` full API, `Unsafe`, `StackWalker`, `MethodHandleNatives`), Netty `Selector`/socket event loops, and LWJGL3/OpenGL/OpenAL JNI bindings, which remain outside `v26.3.0`.
