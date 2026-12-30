# Architecture — `blood26javac`

## OpenJDK 26 11-Package Workspace DAG

`blood26javac` ports OpenJDK 26 (`src/jdk.compiler/share/classes`, pinned commit `baf63fbe`) into an acyclic 11-package Blood 0.0.26 workspace using Zero-RC Arena/ID ownership:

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
```

## Full Compilation Pipeline (Phases 1–4)

```text
  .java / module-info.java           JDK lib/ct.sym + -classpath (.jar / dirs)
             │                                           │
             ▼                                           ▼
      [javac.parser]                               [javac.file]
        UnicodeReader (JLS §3.3)                     ZipArchive (deflate inflate_raw)
        JavaTokenizer -> JavacParser                 CtSymIndex (.sig release profiles)
             │                                       JavacFileManager
             ▼                                           │
      [javac.tree]                                       ▼
        AstPool / Pretty                          [javac.jvm.ClassReader]
             │                                     BinaryClass (+ JVMS Signature)
             └──────────────► [javac.comp] ◄─────────────┘
                                Enter -> MemberEnter -> Attr
                                Flow (AliveAnalyzer + AssignAnalyzer + EffectivelyFinal)
                                Infer (Generics, Wildcards, Diamond, Class<T>)
                                TransTypes (ACC_BRIDGE | ACC_SYNTHETIC bridge methods)
                                LambdaToMethod (SAM + captures + invokedynamic plan)
                                Lower (Nested/Local/Anonymous classes + val$x/this$0)
                                Annotations + JPMS Module
                                     │
                 ┌───────────────────┴───────────────────┐
                 ▼                                       ▼
      [javac.model / processing]                    [javac.jvm]
        Elements / Types / Filer                     Gen -> Code (StackMapTable LUB)
        JSR 269 Multi-Round Loop                     PoolWriter (CP 1..20, BootstrapMethods)
                 │                                   ClassWriter (SE 26 attrs & module-info)
                 └───────────────► [javac.api / javac.main] ◄───┘
                                    CompilationTask · SourceLauncher (--run) · CLI
```

## Verification Coverage

- **Workspace Verification**: `blood check --all-errors` (`0` errors), `blood lint` (`0` findings), `blood test` (`13/13` passed across `javac.code`, `javac.parser`, `javac.file`, `javac.api`, `javac.main`).
- **Differential Verification Against Real JDK 25 `javac` on HotSpot JVM (`java -Xverify:all`)**:
  - Core Java, JLS §3.3 `\uXXXX` unicode escapes, JEP 456/500/511/512/513/530 preview.
  - Dynamic `lib/ct.sym` APIs (`BigInteger`, `LocalDate`, `Collections`, `ArrayList`, `IO`, `Enum`) and external `-classpath` directories & `.jar` archives.
  - Generics, diamond `<>`, generic `for (var s : list)`, generic method inference, `Signature` attributes, and polymorphic `TransTypes` bridge methods.
  - `Flow` valid blank-final initialization and error diagnostics (missing return, uninitialized variable, unreachable statement).
  - Lambdas (capturing & non-capturing), higher-order `Collections.sort` / `ArrayList.forEach`, and all 4 method-reference forms (`String::length`, `Integer::parseInt`, `StringBuilder::new`, `obj::append`) via `invokedynamic LambdaMetafactory.metafactory`.
  - Static nested, anonymous (capturing outer locals via `val$x`), and local classes with `InnerClasses`, `NestHost`, `NestMembers`.
  - Varargs (`ACC_VARARGS` + array packing, user + `String.format`) and `@Retention(RetentionPolicy.RUNTIME)` annotations verified live via Java Reflection (`Class.getAnnotation`).
  - JPMS `module-info.java` -> `module-info.class` (`ACC_MODULE`, `ACC_OPEN`, `ACC_MANDATED`, `ACC_TRANSITIVE`, `exports`, `uses`) verified via `javap -v`.
  - JEP 330/458 `SourceLauncher` (`blood26javac.exe --run`) and `TreePretty` (`--pretty`).
