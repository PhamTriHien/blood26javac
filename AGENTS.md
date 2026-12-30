This is an 18-package Blood workspace (`workspace.blood` + `pkg/*/package.blood`): 11 compiler packages (`javac.*`), 4 pure-Blood JVM runtime/FFI packages (`vm.native`, `vm.runtime`, `vm.exec`, `vm.main`), 1 JDK tools library (`vm.tools`), and 2 CLI entry packages (`vm.jar`, `vm.javap`).
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check --all-errors`, `blood lint`, `blood test`, and build all 4 binaries:
- `blood build javac.main.main -o blood26javac.exe`
- `blood build vm.main.main -o blood26java.exe`
- `blood build vm.jar.main -o blood26jar.exe`
- `blood build vm.javap.main -o blood26javap.exe`
