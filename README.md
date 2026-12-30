# blood26javac

A native **Blood 0.0.26** port of the OpenJDK 26 Java compiler (`jdk.compiler` / `com.sun.tools.javac.*`), structured as an acyclic **11-package Blood workspace** mirroring OpenJDK 26 (`openjdk/jdk26u`, pinned reference commit `baf63fbe`).

## Workspace Architecture (11 Packages — Phases 1–4 Complete)

| Package | Namespace | OpenJDK 26 Mirror | Implemented Capabilities |
|---|---|---|---|
| `pkg/util` | `javac.util` | `com.sun.tools.javac.util` | `Span`, `LineMap`, `Names`, `Convert` (Modified UTF-8), `Options`, `Log` |
| `pkg/code` | `javac.code` | `com.sun.tools.javac.code` | `Source` (34 features), `Target` (v45–v70), `Preview` (JEP 530), 64-bit `Flags`, `TypeTag`, `SemType`, JVMS §4.7.9.1 `Signature` parser/encoder/substitutor, `SymbolTable` |
| `pkg/tree` | `javac.tree` | `com.sun.tools.javac.tree` | Flat arena `AstPool` (`JCTree`), `dump_unit`, full `Pretty` source printer (`pretty_print_unit`) |
| `pkg/parser` | `javac.parser` | `com.sun.tools.javac.parser` | `UnicodeReader` (JLS §3.3 `\uXXXX` + BOM), `Tokens`, `JavaTokenizer`, `JavacParser` (generics, wildcards, diamond `<>`, lambdas, method refs, anonymous/local/nested classes, varargs, annotations, `module-info.java`, JEP 456/511/512/513/530) |
| `pkg/file` | `javac.file` | `com.sun.tools.javac.file` | Pure-Blood `ZipArchive` (`std.compress.deflate.inflate_raw`), JDK `lib/ct.sym` `.sig` indexer (`CtSymIndex`), `JavacFileManager` (auto JDK discovery via `release` file + `-cp` `.jar`/dir) |
| `pkg/jvm` | `javac.jvm` | `com.sun.tools.javac.jvm` | 203 `ByteCodes`, `ClassFile` (CP tags 1–20 + `MethodHandle` ref kinds 1–9), `ClassReader`, `PoolWriter` (`BootstrapMethods`, `InvokeDynamic`, `Module`, `Package`), `ClassWriter` (`StackMapTable`, `Signature`, `Record`, `PermittedSubclasses`, `InnerClasses`, `NestHost`/`NestMembers`, `Runtime*Annotations`, `AnnotationDefault`, `Module`), `Code`, `Gen` |
| `pkg/comp` | `javac.comp` | `com.sun.tools.javac.comp` | Lazy `ClassReader` loader (`ensure_class_loaded`), `Infer` + `TransTypes` (`ACC_BRIDGE | ACC_SYNTHETIC`), `Flow` (AliveAnalyzer + AssignAnalyzer + effectively-final), `LambdaToMethod` (`invokedynamic LambdaMetafactory`), `Lower` (anonymous/local/nested classes + captures), `Annotations`, JPMS `Module` compiler |
| `pkg/model` | `javac.model` | `com.sun.tools.javac.model` | `ElementKind`, `TypeKind`, `TypeMirror`, `TypeElement`, `ExecutableElement`, `VariableElement`, `Elements`, `Types` |
| `pkg/processing` | `javac.processing` | `com.sun.tools.javac.processing` | JSR 269 `Filer`, `RoundEnvironment`, `AnnotationProcessor` multi-round compilation |
| `pkg/api` | `javac.api` | `com.sun.tools.javac.{api,launcher}` | Programmatic `CompilationTask` (with multi-round annotation processing) & JEP 330/458 `SourceLauncher` |
| `pkg/main` | `javac.main` | `com.sun.tools.javac.main` | Native `blood26javac.exe` CLI (`-d`, `-cp`, `--system`, `--release`, `--enable-preview`, `--run`, `--pretty`, `--emit-ast`, `--dump-bytecode`) |

See [docs/PORT_MAP.md](docs/PORT_MAP.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full details.

## Build, Test & Usage

```powershell
# Typecheck, lint (0 findings), run all 13 workspace tests, and build native binary
blood check --all-errors
blood lint
blood test
blood build javac.main.main -o blood26javac.exe

# Compile Java 26 source to JVM classfile v70.0 (default --release 26)
.\blood26javac.exe -d out App.java

# Compile and immediately execute on host HotSpot JVM (SourceLauncher, JEP 330/458)
.\blood26javac.exe --run App.java -- arg1 arg2

# Compile JPMS module-info.java -> module-info.class
.\blood26javac.exe --release 25 -d out module-info.java

# Compile with JEP 530 preview features and inspect bytecode or pretty-printed AST
.\blood26javac.exe --release 26 --enable-preview --dump-bytecode -d out Patterns.java
.\blood26javac.exe --pretty App.java
```
