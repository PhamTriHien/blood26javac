# javac26-blood

A native **Blood 0.0.26** port of the OpenJDK 26 Java compiler (`jdk.compiler` / `com.sun.tools.javac.*`), structured as an acyclic 8-package Blood workspace mirroring OpenJDK 26 (`openjdk/jdk26u`, pinned reference commit `baf63fbe`).

## Architecture Overview

The compiler is organized in [workspace.blood](workspace.blood) into 8 packages mirroring `com.sun.tools.javac.*`, using Zero-RC Arena/ID ownership in place of Java GC object graphs:

| Package | Namespace | OpenJDK 26 Mirror | Key Components |
|---|---|---|---|
| `pkg/util` | `javac.util` | `com.sun.tools.javac.util` | `Span`, `LineMap`, `Names`, `Convert` (Modified UTF-8), `Options`, `Log` |
| `pkg/code` | `javac.code` | `com.sun.tools.javac.code` | `Source` (34 features), `Target` (v45–v70), `Preview` (JEP 530), 64-bit `Flags`, `TypeTag`, `SemType` + JVMS descriptors, `SymbolTable` |
| `pkg/tree` | `javac.tree` | `com.sun.tools.javac.tree` | Flat arena `AstPool`, `JCTree` nodes (`ExprId`, `StmtId`, `TypeId`, `PatternId`), `dump_unit` |
| `pkg/parser` | `javac.parser` | `com.sun.tools.javac.parser` | `UnicodeReader` (JLS §3.3 `\uXXXX` + BOM strip), `Tokens`, `JavaTokenizer`, `JavacParser` |
| `pkg/file` | `javac.file` | `com.sun.tools.javac.file` | Pure-Blood `ZipArchive` (`std.compress.deflate.inflate_raw`), JDK `lib/ct.sym` `.sig` indexer (`CtSymIndex`), `JavacFileManager` |
| `pkg/jvm` | `javac.jvm` | `com.sun.tools.javac.jvm` | 203 `ByteCodes`, `ClassFile` (CP tags 1–20), `ClassReader`, `PoolWriter`, `ClassWriter`, `Code` (`StackMapTable`), `Gen` |
| `pkg/comp` | `javac.comp` | `com.sun.tools.javac.comp` | On-demand binary class loader (`ensure_class_loaded`), multi-file Enter/MemberEnter/Attr/Check, 3-tier overload resolution, JEP 456/500/511/512/513/530 checks |
| `pkg/main` | `javac.main` | `com.sun.tools.javac.main` | Compiler driver (`compile_sources_with_fm`, `compile_files_to_disk`) and `javac26` CLI |

See [docs/PORT_MAP.md](docs/PORT_MAP.md) for the complete 348-file OpenJDK 26 inventory and mapping, and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for pipeline and verification details.

## Real JDK Symbol & Classpath Loading

Unlike toy compilers with hardcoded stdlib tables, `javac26-blood` resolves JDK platform APIs and third-party libraries directly from real binary classfiles:

- **JDK `lib/ct.sym`**: Automatically discovers the best matching installed JDK (or `--system <jdk_home>`), inflates compressed `.sig` entries in pure Blood (`ZipArchive` + `CtSymIndex`), and parses them with `javac.jvm.read_binary_class` (`ClassReader`) — enabling dynamic use of real JDK classes such as `java.math.BigInteger`, `java.time.LocalDate`, `java.util.Collections`, `java.lang.Enum`, and `java.lang.IO`, plus JEP 511 `import module java.base;`.
- **External `-cp` / `-classpath`**: Supports both compiled `.class` directories and `.jar` archives (Windows `;` and POSIX `:` separators).

## Target Releases

| `--release` | ClassFile Major | Minor (standard / `--enable-preview`) | Notes |
|---|---|---|---|
| `8`–`24` | `52`–`68` | `0` / `65535` | Historical JDK targets supported via `ct.sym` |
| `25` | `69` (`0x0045`) | `0` / `65535` | Java 25 LTS (verified directly on HotSpot JDK 25 `java -Xverify:all`) |
| `26` (default) | `70` (`0x0046`) | `0` / `65535` | Java 26 (JLS 26 + JEP 530 fourth preview) |

## Build, Test & Usage

```powershell
# Typecheck, lint (0 findings), run workspace tests, and build native binary
blood check --all-errors
blood lint
blood test
blood build javac.main.main -o javac26.exe

# Compile Java 26 source to JVM classfile v70.0 (default --release 26)
.\javac26.exe -d out Hello.java

# Compile targeting JDK 25 with external JAR/directory classpath and run on HotSpot JVM
.\javac26.exe --release 25 -cp mylib.jar -d out App.java
java -Xverify:all -cp "out;mylib.jar" App

# Compile with JEP 530 preview features and inspect bytecode via ClassReader
.\javac26.exe --release 26 --enable-preview --dump-bytecode -d out Patterns.java
```
