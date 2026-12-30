# blood26javac

A native **Blood 0.0.26** standalone JDK 26 toolchain mirroring OpenJDK 26 (`openjdk/jdk26u`, reference commit `baf63fbe`), structured as an acyclic **18-package Blood workspace** producing 4 native Windows x64 binaries with zero stock `java.exe` dependency:

- `blood26javac.exe` — Java 26 compiler (`javac.*`, `@argfile`, Gradle/Loom CLI flags, `--run --vm blood|hotspot`)
- `blood26java.exe` — Pure-Blood JVM runtime (`vm.native`, `vm.runtime`, `vm.exec`, `vm.main`)
- `blood26jar.exe` — Pure-Blood JAR archiver (`--create`, `--list`, `--extract`, `-e`, `-C`, DEFLATE + IEEE CRC-32)
- `blood26javap.exe` — Pure-Blood classfile disassembler (`-v`, `-c`, `-p`, `-cp`)

## Workspace Architecture (18 Packages — `v26.3.0`)

| Group | Packages | Highlights |
|---|---|---|
| Compiler (`javac.*`) | `util`, `code`, `tree`, `parser`, `file`, `jvm`, `comp`, `model`, `processing`, `api`, `main` | JLS §3.3, JEP 456/511/512/513/530, ZIP64 + `ct.sym` + MR-JAR, `ClassReader`/`ClassWriter`, `StackMapTable` LUB, `OP_WIDE`, TWR `addSuppressed`, `Synchronized`, `multianewarray`, multi-dim array initializers, compound assigns on narrow/boxed types, `@argfile`, in-process `--run --vm blood` |
| Native Bridge | `vm.native` | Real Windows `kernel32.dll` `LoadLibraryA`/`GetProcAddress`/`FreeLibrary` FFI registry (`NativeLibraryRegistry`) |
| JVM Runtime | `vm.runtime` | `JvmVal`, `VmHeap` (Mark-Sweep GC tracing objects/arrays/closures/maps/causes/atomics, re-entrant monitors + wait queues), `VmClassLoader` (`defineClass`, resource loading, 80+ `java.base` builtins), structural `verify_method_code`/`verify_class_bytes` bytecode verifier |
| JVM Execution | `vm.exec` | Cooperative round-robin multi-threaded interpreter (`VmThread`, `wait`/`notify`/`notifyAll`, `sleep`/`join`/`yield`), full `invokedynamic` (`StringConcatFactory`, `ObjectMethods`, `LambdaMetafactory`), opcodes including `dup_x1/x2`, `dup2_x1/x2`, `frem`/`drem`, `jsr`/`ret`, real `StackTraceElement` traces with `Caused by:` chains, modularized `natives_lang.blood`, `natives_util.blood`, `natives_regex.blood`, and `natives_math.blood` (Reflection, `MethodHandles`, `Math`/`StrictMath`, arbitrary-precision `BigInteger`, `String`/`CharSequence`, regex with capture groups, Collections/`EnumSet`/`TreeMap`, `Stream`/`Collectors`, lazy `ServiceLoader`, `ResourceBundle`/`MessageFormat`, `Timer`/`UUID`/`Package`, `Optional`, `Random` LCG, `Base64`, `ByteBuffer`, `ZipFile`/ZipFS, `CRC32`, `MessageDigest` SHA-256/384/512, `Files`/`Paths`, `StringWriter`/`PrintWriter`, `Atomic*`, `ClassLoader`/`URLClassLoader`) |
| CLI & Tools | `vm.main`, `vm.tools` | HotSpot drop-in flags (`-cp`, `-jar`, `-Dkey=val`, `-Xverify:all|none`, `-Xmx`/`-Xms`, `-ea`/`-da`, `--enable-preview`, `--gc-threshold`, `--gc-stats`), `blood26jar.exe`, `blood26javap.exe` |

## Live Minecraft Fabric 26.4.1 Execution Milestone

On pure-Blood `blood26java.exe` (zero `java.exe`), launching real `net.fabricmc.loader.impl.launch.server.FabricServerLauncher nogui` against Fabric Loader `0.20.1`, OW2 ASM `9.10.1`, SpongePowered Mixin `0.8.7`, and `minecraft-extracted_server.jar` (`26.4.1`) completes `LibClassifier`, `EntrypointPatch`/`BrandingPatch`, `ModDiscoverer`, Sat4j `ModSolver` (`BigInteger`), `ModResolver`, `ResultAnalyzer`, `FabricLoaderImpl.load()`, `FabricMixinBootstrap` (`Service=Knot/Fabric`), real ZipFS manifest loading, and enters **`net.minecraft.server.Main.main(Main.java:72)` → `net.minecraft.SharedConstants.<clinit>(SharedConstants.java:185)`**.
With all 41 Minecraft server library JARs on `-cp` (49 JARs total), boot progresses into real Apache Log4j2 `Level.<clinit>` → `StatusLogger.<clinit>`. Full 3D Minecraft Client / production dedicated server tick loops still require the remaining OpenJDK `java.base` surface (`Properties`, `Unsafe`, `StackWalker`, Netty `Selector`/sockets) and LWJGL3/OpenGL/OpenAL JNI bindings.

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
