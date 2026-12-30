# blood26javac

A native **Blood 0.0.26** port of the OpenJDK 26 Java compiler (`jdk.compiler` / `com.sun.tools.javac.*`) paired with a pure-Blood JVM runtime (`blood26java.exe`), structured as an acyclic **14-package Blood workspace** mirroring OpenJDK 26 (`openjdk/jdk26u`, pinned reference commit `baf63fbe`).

## Workspace Architecture (14 Packages — Phase 1 `v26.2.0`)

### Compiler (`javac.*`, 11 Packages)

| Package | Namespace | OpenJDK 26 Mirror | Implemented Capabilities |
|---|---|---|---|
| `pkg/util` | `javac.util` | `com.sun.tools.javac.util` | `Span` (`NO_FILE_ID`), `LineMap` (LF/CRLF/CR, UTF-8 scalar columns, BOM), `Names`, `Convert` (Modified UTF-8), `Options`, `Log` |
| `pkg/code` | `javac.code` | `com.sun.tools.javac.code` | `Source` (34 features), `Target` (v45–v70), `Preview` (JEP 530), 64-bit `Flags`, `TypeTag`, `SemType`, JVMS §4.7.9.1 `Signature`, `SymbolTable` (`common_superclass`, binary metadata) |
| `pkg/tree` | `javac.tree` | `com.sun.tools.javac.tree` | Flat arena `AstPool` (`JCTree`, `Synchronized`, `is_compact`, `empty_dims`, `package_annotations`), `dump_unit`, `Pretty` (`pretty_print_unit`) |
| `pkg/parser` | `javac.parser` | `com.sun.tools.javac.parser` | `UnicodeReader` (JLS §3.3 `\uXXXX` + BOM), `Tokens`, `JavaTokenizer` (hex/trailing-dot floats, `0b`), `JavacParser` (`0xFF`, `gt_split` generics, `synchronized`, `yield (expr)`, `package-info`, JEP 456/511/512/513/530) |
| `pkg/file` | `javac.file` | `com.sun.tools.javac.file` | Pure-Blood `ZipArchive` (ZIP64, EOCD validation, `open_jar_filtered`), JDK `lib/ct.sym` `.sig` indexer (`CtSymIndex`), `JavacFileManager` (ordered `-cp`, wildcards, Multi-Release JAR, JDK 8–26 `release` parsing) |
| `pkg/jvm` | `javac.jvm` | `com.sun.tools.javac.jvm` | 203 `ByteCodes`, `ClassFile`, `ClassReader` (IEEE-754 `f32_from_bits`/`f64_from_bits`, CP 1–20, `ExceptionHandler`, `LineNumberTable`, `BootstrapMethods`, annotations), `PoolWriter`, `ClassWriter`, `Code` (`OP_WIDE`, hierarchy LUB `StackMapTable`), `Gen` (`FinalizerKind` unwinding, TWR `addSuppressed`, `Synchronized`, `multianewarray`, JEP 530 exactness checks) |
| `pkg/comp` | `javac.comp` | `com.sun.tools.javac.comp` | Lazy `ClassReader` loader, `Infer` + `TransTypes` (overload-safe `ACC_BRIDGE`), `Flow` (branch `assigned_once` merge + `Synchronized`), `LambdaToMethod`, `Lower`, `Annotations` (external `@Retention(RUNTIME)`), JPMS `Module` compiler |
| `pkg/model` | `javac.model` | `com.sun.tools.javac.model` | `ElementKind`, `TypeKind`, `TypeMirror`, `TypeElement`, `ExecutableElement`, `VariableElement`, `Elements`, `Types` (transitive interface BFS + array covariance) |
| `pkg/processing` | `javac.processing` | `com.sun.tools.javac.processing` | JSR 269 `Filer`, `RoundEnvironment`, `AnnotationProcessor` multi-round compilation |
| `pkg/api` | `javac.api` | `com.sun.tools.javac.{api,launcher}` | Programmatic `CompilationTask` (early exit on `--pretty`/`--emit-ast`) & JEP 330/458 `SourceLauncher` (unique temp dir + recursive cleanup) |
| `pkg/main` | `javac.main` | `com.sun.tools.javac.main` | Native `blood26javac.exe` CLI (`-d`, `-cp`, `--system`, `--release`, `--enable-preview`, `--run`, `--pretty`, `--emit-ast`, `--dump-bytecode`) |

### Pure-Blood JVM Runtime (`vm.*`, 3 Packages)

| Package | Namespace | Implemented Capabilities |
|---|---|---|
| `pkg/vm_runtime` | `vm.runtime` | `JvmVal`, `VmHeap` (objects, strings, `StringBuilder`, arrays, `multianewarray`, monitors, Mark-Sweep GC), `VmClassLoader` (`.class`/JAR loader, builtin `java.lang.*` incl. `Enum`/`Throwable` fields, assignability) |
| `pkg/vm_exec` | `vm.exec` | Pure-Blood JVM bytecode interpreter (`invokedynamic` `StringConcatFactory` & `ObjectMethods`, exceptions/`addSuppressed`, `synchronized`, `wide`, `multianewarray`, enums, boxing, arrays, inherited builtin dispatch) |
| `pkg/vm_main` | `vm.main` | Native `blood26java.exe` CLI (`-cp`, `-jar`, `--release`, `--gc-threshold`, `--gc-stats`, `--version`) |

See [docs/PORT_MAP.md](docs/PORT_MAP.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details.

## Build, Test & Usage

```powershell
# Typecheck, lint (0 findings), run all 36 workspace tests, and build both native binaries
blood check --all-errors
blood lint
blood test
blood build javac.main.main -o blood26javac.exe
blood build vm.main.main -o blood26java.exe

# Compile Java 26 source to JVM classfile v70.0 (default --release 26)
.\blood26javac.exe -d out App.java

# Execute compiled bytecode directly on the pure-Blood JVM (zero java.exe dependency)
.\blood26java.exe --gc-threshold 256 --gc-stats -cp out App

# Compile and immediately execute on host HotSpot JVM (SourceLauncher, JEP 330/458)
.\blood26javac.exe --run App.java -- arg1 arg2

# Compile with JEP 530 preview features and inspect bytecode or pretty-printed AST
.\blood26javac.exe --release 26 --enable-preview --dump-bytecode -d out Patterns.java
.\blood26javac.exe --pretty App.java
```
