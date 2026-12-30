# OpenJDK 26 (`jdk.compiler`) -> Blood 0.0.26 Port Map

- **Upstream Repository**: `https://github.com/openjdk/jdk26u.git`
- **Pinned Upstream Commit**: `baf63fbe` (`src/jdk.compiler/share/classes`)
- **Upstream Inventory**: **348 `.java` files** (**6,138,431 bytes**) across 19 packages
- **Target Architecture**: Acyclic 8-package Blood Workspace (`workspace.blood`) using Zero-RC Arena/ID ownership (`TreeId`, `ExprId`, `StmtId`, `TypeId`, `PatternId`, `NameId`) instead of GC cyclic object graphs.

## Package-Level 1:1 Mapping & Phase Roadmap

| Upstream OpenJDK 26 Package | Files | Bytes | Blood Package | Phase 1 Status | Planned Full Parity Scope |
|---|---:|---:|---|---|---|
| `com.sun.tools.javac.util` | 45 | 428,523 | `pkg/util` (`javac.util`) | Core ported | `Position`, `LineMap`, `Names` interning, `Options`, `JCDiagnostic`, `Log`, `Convert` (Modified UTF-8) |
| `com.sun.tools.javac.code` | 26 | 807,113 | `pkg/code` (`javac.code`) | Core ported | Exact JDK 26 `Source` (34 features), `Target` (v45..v70), `Preview` (JEP 530), 64-bit `Flags`, `TypeTag`, `Kinds`, `SemType` + JVM descriptor parser, `Symtab`, `BinaryClass` |
| `com.sun.tools.javac.tree` | 12 | 426,144 | `pkg/tree` (`javac.tree`) | Core ported | Arena `AstPool` (`JCTree`), `Pretty` AST printer, JLS 26 nodes |
| `com.sun.tools.javac.parser` | 15 | 462,981 | `pkg/parser` (`javac.parser`) | Core ported | Exact JLS §3.3 `UnicodeReader`, exact JDK 26 `Tokens` (115 `TokenKind`s), `JavaTokenizer`, `JavacParser` |
| `com.sun.tools.javac.file` | 8 | 199,821 | `pkg/file` (`javac.file`) | Core ported | Pure-Blood `ZipArchive` (Deflate via `std.compress`), real JDK `lib/ct.sym` `.sig` loader, `-classpath` `.jar`/dir loader (`JavacFileManager`) |
| `com.sun.tools.javac.jvm` | 18 | 569,076 | `pkg/jvm` (`javac.jvm`) | Core ported | Exact JDK 26 `ByteCodes` (all 203 JVM + virtual opcodes), binary `ClassReader` (CP + fields + methods + attrs -> `BinaryClass`), `PoolWriter`, `ClassWriter` + `StackMapTable`, `Code`, `Gen` |
| `com.sun.tools.javac.comp` | 34 | 1,950,551 | `pkg/comp` (`javac.comp`) | Core ported (Phase 2 expands) | Multi-file `Enter`/`Attr`/`Resolve`/`Check` wired to lazy `ClassReader` + `ct.sym` + `.jar`, JEP 456/500/511/512/513/530; Phase 2: full generic inference (`Infer`), `Flow`, `TransTypes`, `LambdaToMethod`, `Lower` |
| `com.sun.tools.javac.main` | 7 | 211,512 | `pkg/main` (`javac.main`) | Core ported | `Option`, `Arguments` (`-d`, `-cp`/`-classpath`, `--system`, `--release`, `--enable-preview`, `--emit-ast`, `--dump-bytecode`), `JavaCompiler`, `Main` |
| `com.sun.tools.javac.platform` | 5 | 26,806 | `pkg/file` (`CtSymIndex`) | Integrated in Phase 1 | Reads JDK `lib/ct.sym` release profiles (`8`..`P`/`Q`) directly |
| `com.sun.tools.javac.api` | 13 | 255,134 | Phase 4 | Pending | Programmatic `JavaCompiler` / `CompilationTask` API |
| `com.sun.tools.javac.model` | 4 | 64,899 | Phase 4 | Pending | `javax.lang.model` mirror bridge |
| `com.sun.tools.javac.processing` | 6 | 153,655 | Phase 4 | Pending | Annotation processing rounds |
| `com.sun.tools.javac.launcher` | 10 | 71,874 | Phase 4 | Pending | Source-file launcher mode |
| `com.sun.source.{tree,doctree,util}` | 140 | 476,581 | Phase 4 | Pending | Public AST / DocTree visitor APIs |
| `com.sun.tools.doclint` / `serialver` / `module-info` | 5 | 33,761 | Phase 4 | Pending | Auxiliary JDK tools |

## Key Phase 1 OpenJDK 26 1:1 Ported Files

| Upstream JDK 26 File | Ported Blood File | Verified Fidelity |
|---|---|---|
| `util/Position.java`, `util/Log.java`, `util/JCDiagnostic.java` | `pkg/util/position.blood`, `pkg/util/log.blood` | Byte spans, binary-search `LineMap`, caret diagnostics |
| `util/Names.java`, `util/Name.java`, `util/Convert.java` | `pkg/util/names.blood`, `pkg/util/convert.blood` | Interned `NameId` table, JVMS §4.4.7 Modified UTF-8 |
| `util/Options.java` | `pkg/util/options.blood` | Release, preview, classpath, system JDK, dump flags |
| `code/Source.java` | `pkg/code/source.blood` | `JDK1_2`..`JDK26` (`DEFAULT=JDK26`) + all 34 `Source.Feature`s incl. `CAPTURE_MREF_RETURN_TYPE(JDK26)` |
| `jvm/Target.java` | `pkg/code/target.blood` | `JDK1_1`(45.3)..`JDK1_26`(70.0) + target capability predicates |
| `code/Preview.java` | `pkg/code/preview.blood` | JDK 26 `is_preview(Feature)` (`PRIMITIVE_PATTERNS` JEP 530) |
| `code/Flags.java` | `pkg/code/flags.blood` | Full 64-bit JDK 26 flag bitmask (`PUBLIC`..`MATCH_BINDING`) |
| `code/TypeTag.java`, `code/Kinds.java` | `pkg/code/typetag.blood` | Exact `TypeTag` & `Kind` enums |
| `code/Type.java`, `code/Symbol.java`, `code/Symtab.java` | `pkg/code/types.blood`, `pkg/code/symtab.blood` | `SemType`, JVM descriptor encoder/parser, `BinaryClass`, `SymbolTable`, `TypedProgram` |
| `parser/UnicodeReader.java` | `pkg/parser/unicode_reader.blood` | Exact JLS §3.3 `\uXXXX` escape preprocessing (even/odd backslash rule + `\uuuuXXXX`) |
| `parser/Tokens.java` | `pkg/parser/tokens.blood` | Exact JDK 26 `TokenKind` + `TokenTag` + keyword table |
| `parser/JavaTokenizer.java`, `parser/JavacParser.java` | `pkg/parser/tokenizer.blood`, `pkg/parser/parser.blood` | Full JLS 26 lexer & parser over `UnicodeReader` |
| `file/JavacFileManager.java`, `platform/JDKPlatformProvider.java` | `pkg/file/zip.blood`, `pkg/file/ctsym.blood`, `pkg/file/file_manager.blood` | Pure-Blood ZIP/Deflate reader, real `ct.sym` `.sig` loader, `-classpath` `.jar`/`.class` loader |
| `jvm/ByteCodes.java`, `jvm/ClassFile.java`, `jvm/ClassReader.java` | `pkg/jvm/bytecodes.blood`, `pkg/jvm/classfile.blood`, `pkg/jvm/class_reader.blood` | Full 203 JVM opcodes, binary `.class`/`.sig` reader -> `BinaryClass` |
| `jvm/PoolWriter.java`, `jvm/ClassWriter.java`, `jvm/Code.java`, `jvm/Gen.java` | `pkg/jvm/pool_writer.blood`, `pkg/jvm/class_writer.blood`, `pkg/jvm/code.blood`, `pkg/jvm/gen.blood` | JVMS SE 25/26 classfile writer + HotSpot-verifiable `StackMapTable` |
| `comp/Enter.java`, `comp/Attr.java`, `comp/Check.java`, `comp/Resolve.java` | `pkg/comp/checker.blood` | Lazy binary class loading from `ct.sym`/JAR/dirs + JLS 26 type/preview checks |
| `main/Option.java`, `main/JavaCompiler.java`, `main/Main.java` | `pkg/main/compiler.blood`, `pkg/main/main.blood` | Full CLI driver & `javac26.exe` entry point |
