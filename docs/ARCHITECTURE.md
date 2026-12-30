# Architecture — `javac26-blood`

## OpenJDK 26 Port Architecture

`javac26-blood` ports OpenJDK 26 (`src/jdk.compiler/share/classes`, pinned commit `baf63fbe`) into an acyclic 8-package Blood 0.0.26 workspace. Package dependencies form a strict DAG:

```text
                      javac.util
                          │
                      javac.code
                   ╱      │      ╲
         javac.tree   javac.file  javac.jvm
             │            │           │
        javac.parser      │           │
             │            │           │
             └──────► javac.comp ◄────┘
                          │
                      javac.main
```

## Compilation Pipeline

```text
  .java source files           JDK lib/ct.sym + -classpath (.jar / dirs)
         │                                       │
         ▼                                       ▼
  [javac.parser]                         [javac.file]
    UnicodeReader (JLS §3.3 \uXXXX)        ZipArchive (deflate inflate_raw)
    JavaTokenizer -> JavacParser           CtSymIndex (.sig release lookup)
         │                                 JavacFileManager
         ▼                                       │
  [javac.tree]                                   ▼
    AstPool + CompilationUnit             [javac.jvm.ClassReader]
         │                                 BinaryClass (.class / .sig)
         └──────────────► [javac.comp] ◄─────────┘
                            Enter -> MemberEnter -> Attr -> Check
                            Lazy ensure_class_loaded + overload scoring
                            JEP 456 / 500 / 511 / 512 / 513 / 530 checks
                                 │
                                 ▼
                           [javac.jvm]
                            Gen -> Code (StackMapTable) -> PoolWriter -> ClassWriter
                                 │
                                 ▼
                           [javac.main]
                            Disk .class writer + CLI (--release, -cp, --system, --enable-preview)
```

## Key Design Decisions

1. **Zero-RC Arena/ID Ownership (`AstPool`)**: Every expression, statement, type node, and pattern is stored in contiguous `Vec` arenas indexed by `@derive(Copy, Eq)` handle structs (`ExprId`, `StmtId`, `TypeId`, `PatternId`). Side tables (`TypedProgram`) attach resolved types, call targets, field targets, and constructors directly by node ID without cyclic references.
2. **Authentic Binary Class Loading (`JavacFileManager` + `ClassReader`)**:
   - `JavacFileManager.open` inspects `--system`, `JAVA_HOME`, and standard JDK installation directories via each JDK's `release` file (`JAVA_VERSION`) to select the highest compatible `lib/ct.sym`.
   - `CtSymIndex` indexes `<release_chars>/<module>/<internal_name>.sig` entries and builds a `module:SimpleName` index for JEP 511 (`import module M;`).
   - `javac.comp.ensure_class_loaded` lazily parses `.class`/`.sig` files (and recursively their superclasses and interfaces) via `javac.jvm.read_binary_class` into `SymbolTable`, ensuring real subtype hierarchies and inherited methods (such as `java.lang.Enum.ordinal()` / `name()`) work identically to OpenJDK `javac`.
3. **HotSpot-Verifiable `StackMapTable` Generation**: `javac.jvm.Code` tracks abstract operand-stack and local-variable verification types (`VType`) at every instruction and records exact frames at every branch target and exception handler so emitted bytecode passes `java -Xverify:all`.
4. **Java 26 Language & JEP Coverage (Phase 1)**:
   - **JLS §3.3**: `UnicodeReader` handles `\uXXXX`, repeated `u`, even/odd backslash counting, source offset remapping, and UTF-8 BOM stripping.
   - **JEP 456**: Unnamed variables and catch parameters (`_`).
   - **JEP 500**: Strict `final` reassignment checks.
   - **JEP 511**: `import module M;` backed by real `ct.sym` module exports.
   - **JEP 512**: Compact source files (`void main()`) with synthesized implicit `final` class, `main(String[])` bridge, and real `java.lang.IO`.
   - **JEP 513**: Flexible constructor bodies with prologue validation ahead of `super(...)`/`this(...)`.
   - **JEP 530**: Primitive types in patterns, `instanceof`, and `switch` gated behind `--enable-preview` (minor version `65535`), with unconditional exactness and runtime range/losslessness checks.

## Verification Strategy

- **Unit & Integration Tests (`blood test`)**: 10 workspace tests covering `Source`/`Target`/`Preview`/`Flags` tables, JVMS descriptors, `UnicodeReader`, parser, real host `ct.sym` inflation, `ClassReader`, `MemFs` multi-file compilation, and live `ct.sym` compilation.
- **Differential Testing Against Real `javac`**: Identical Java programs (core Java + JLS §3.3 escapes, dynamic `ct.sym` JDK APIs, JEP 511/512 compact modules, sealed/records/enums/JEP 513/JEP 530 preview, and real `javac`-built `-classpath` dirs & `.jar` archives) are compiled with both JDK 25 `javac` and `javac26.exe` and executed under `java -Xverify:all` to verify identical stdout and exit codes.

See [docs/PORT_MAP.md](PORT_MAP.md) for the file-by-file OpenJDK 26 mapping and Phases 2–4 roadmap.
