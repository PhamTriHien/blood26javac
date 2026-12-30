# Architecture — `blood26javac` & `blood26java`

## OpenJDK 26 14-Package Workspace DAG (`v26.2.0`)

`blood26javac` ports OpenJDK 26 (`src/jdk.compiler/share/classes`, pinned commit `baf63fbe`) and adds a pure-Blood JVM runtime (`vm.*`) in an acyclic 14-package Blood 0.0.26 workspace using Zero-RC Arena/ID ownership:

```text
                      javac.util
                          │
                      javac.code
                   ╱      │      ╲
         javac.tree   javac.file  javac.jvm
          ╱      ╲        │           │
   javac.parser  javac.model          │
         │        │       │           │
         │  javac.processing          │
         │        │       │           │
         └───► javac.comp ◄───────────┘
                   │
               javac.api  (CompilationTask, Multi-Round Processing, SourceLauncher)
                   │
               javac.main (blood26javac.exe CLI)

   javac.{file,code,jvm} ──► vm.runtime (JvmVal, VmHeap Mark-Sweep GC, VmClassLoader)
                                 │
                              vm.exec   (Bytecode Interpreter, indy, Exceptions, Monitors)
                                 │
                              vm.main   (blood26java.exe CLI)
```

## End-to-End Compiler & Pure-Blood JVM Pipeline

```text
  .java / module-info.java           JDK lib/ct.sym + -classpath (.jar / dirs)
             │                                           │
             ▼                                           ▼
      [javac.parser]                               [javac.file]
        UnicodeReader (JLS §3.3)                     ZipArchive (ZIP64 + deflate)
        JavaTokenizer -> JavacParser                 CtSymIndex (.sig release profiles)
             │                                       JavacFileManager (ordered -cp, MR-JAR)
             ▼                                           │
      [javac.tree]                                       ▼
        AstPool / Pretty                          [javac.jvm.ClassReader]
             │                                     BinaryClass (CP 1..20, BSM, Handlers,
             └──────────────► [javac.comp] ◄──────   LineNumbers, Annotations, IEEE-754)
                                Enter -> MemberEnter -> Attr
                                Flow (AliveAnalyzer + AssignAnalyzer + branch merge)
                                Infer (Generics, Wildcards, Diamond, Class<T>)
                                TransTypes (overload-safe ACC_BRIDGE | ACC_SYNTHETIC)
                                LambdaToMethod (SAM + captures + invokedynamic plan)
                                Lower (Nested/Local/Anonymous classes + val$x/this$0)
                                Annotations + JPMS Module
                                     │
                 ┌───────────────────┴───────────────────┐
                 ▼                                       ▼
      [javac.model / processing]                    [javac.jvm]
        Elements / Types (BFS/arrays)                Gen -> Code (OP_WIDE, LUB StackMap)
        JSR 269 Multi-Round Loop                     PoolWriter (CP 1..20, BootstrapMethods)
                 │                                   ClassWriter (SE 26 attrs & module-info)
                 └───────────────► [javac.api / javac.main] ◄───┘
                                    blood26javac.exe (emit .class)
                                             │
                                             ▼
                                   [vm.runtime -> vm.exec -> vm.main]
                                    blood26java.exe (direct bytecode execution,
                                    invokedynamic, Mark-Sweep GC, zero java.exe)
```

## Verification Coverage (`v26.2.0`)

- **Workspace Verification**: `blood check --all-errors` (`0` errors), `blood lint` (`0` findings), `blood test` (`36/36` passed across `javac.util`, `javac.code`, `javac.tree`, `javac.parser`, `javac.file`, `javac.model`, `javac.comp`, `javac.jvm`, `javac.api`, `javac.main`, `vm.main`).
- **Differential Verification Against Real JDK 25 `javac` on HotSpot JVM (`java -Xverify:all`)**:
  - `run_diff.ps1` (`7/7`) + `run_diff_phase23.ps1` (`7/7`) = `14/14`.
- **Direct Pure-Blood JVM vs HotSpot Parity (`Parity26`)**:
  - Compiles `Parity26.java` with `blood26javac.exe --enable-preview` and runs byte-for-byte identical stdout on both `java -Xverify:all --enable-preview` and `blood26java.exe --gc-threshold 256 --gc-stats` (verifying `gc_runs > 0`).
- **Minecraft Fabric 26.4.1 Harness**:
  - 7/7 end-to-end stages including Dedicated Server & Desktop Client Session 1 verification.
