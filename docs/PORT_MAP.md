# OpenJDK 26 (`jdk.compiler`) -> Blood 0.0.26 Port Map

- **Upstream Repository**: `https://github.com/openjdk/jdk26u.git`
- **Pinned Upstream Commit**: `baf63fbe` (`src/jdk.compiler/share/classes`)
- **Upstream Inventory**: **348 `.java` files** (**6,138,431 bytes**) across 19 packages
- **Target Architecture**: Acyclic **11-package Blood Workspace** (`workspace.blood`) using Zero-RC Arena/ID ownership (`ExprId`, `StmtId`, `TypeId`, `PatternId`, `NameId`).

## Package-Level 1:1 Mapping (All Phases 1–4 Implemented)

| Upstream OpenJDK 26 Package | Files | Bytes | Blood Package | Status | Implemented Modules |
|---|---:|---:|---|---|---|
| `com.sun.tools.javac.util` | 45 | 428,523 | `pkg/util` (`javac.util`) | Complete | `position.blood`, `names.blood`, `convert.blood`, `options.blood`, `log.blood` |
| `com.sun.tools.javac.code` | 26 | 807,113 | `pkg/code` (`javac.code`) | Complete | `source.blood` (34 features), `target.blood` (v45..v70), `preview.blood`, `flags.blood` (64-bit), `typetag.blood`, `types.blood`, `signature.blood` (JVMS §4.7.9.1), `symtab.blood` |
| `com.sun.tools.javac.tree` | 12 | 426,144 | `pkg/tree` (`javac.tree`) | Complete | `jctree.blood` (Arena `AstPool` + `ModuleDecl` + `Annotation` + generics), `pretty.blood` (`Pretty.java`) |
| `com.sun.tools.javac.parser` | 15 | 462,981 | `pkg/parser` (`javac.parser`) | Complete | `unicode_reader.blood` (JLS §3.3), `tokens.blood` (JDK 26 `TokenKind`), `tokenizer.blood`, `parser.blood` |
| `com.sun.tools.javac.file` + `platform` | 13 | 226,627 | `pkg/file` (`javac.file`) | Complete | `zip.blood` (`std.compress.deflate.inflate_raw`), `ctsym.blood` (JDK `lib/ct.sym` `.sig`), `file_manager.blood` (`find_jdk_home` + `-cp` JAR/dir) |
| `com.sun.tools.javac.jvm` | 18 | 569,076 | `pkg/jvm` (`javac.jvm`) | Complete | `bytecodes.blood` (203 opcodes), `classfile.blood` (CP 1..20, `REF_*`, `MOD_ACC_*`), `class_reader.blood`, `pool_writer.blood` (`BootstrapMethods`, `MethodHandle`, `InvokeDynamic`, `Module`, `Package`), `class_writer.blood` (full SE 26 attrs), `code.blood` (`StackMapTable` LUB), `gen.blood` |
| `com.sun.tools.javac.comp` | 34 | 1,950,551 | `pkg/comp` (`javac.comp`) | Complete | `checker.blood` (`Enter`/`Attr`/`Check`/`Resolve`/`Lower`), `flow.blood` (`Flow`), `infer.blood` (`Infer` + `TransTypes` bridges), `lambda_to_method.blood` (`LambdaToMethod`), `annotations.blood` (Annotations + JPMS `Module`) |
| `com.sun.tools.javac.model` | 4 | 64,899 | `pkg/model` (`javac.model`) | Complete | `elements.blood` (`ElementKind`, `TypeKind`, `TypeMirror`, `TypeElement`, `ExecutableElement`, `VariableElement`, `Elements`, `Types`) |
| `com.sun.tools.javac.processing` | 6 | 153,655 | `pkg/processing` (`javac.processing`) | Complete | `round.blood` (JSR 269 `Filer`, `RoundEnvironment`, `AnnotationProcessor`) |
| `com.sun.tools.javac.api` + `launcher` | 23 | 327,008 | `pkg/api` (`javac.api`) | Complete | `task.blood` (`CompilationTask` + multi-round processing loop), `launcher.blood` (JEP 330/458 `SourceLauncher`) |
| `com.sun.tools.javac.main` | 7 | 211,512 | `pkg/main` (`javac.main`) | Complete | `compiler.blood`, `main.blood` (`blood26javac.exe` CLI with `--run`, `--pretty`, `--emit-ast`, `--dump-bytecode`) |
