## Record

Timecraft records a trace of execution to a log, and stores the log and the WebAssembly module that was executed in its local registry.

Here's an example:

```console
$ cat hello.go
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
}
```

```console
$ GOOS=wasip1 GOARCH=wasm gotip build -o hello.wasm hello.go
$ timecraft run hello.wasm
c514937d-84e5-4696-919c-a09e96256b95
Hello, World!
```

The first line written to stderr is an identifier for the process.
Each time you run your application, a new identifier will be generated.
The identifier can be used to replay or analyze execution at a later stage.

## Replay

To replay execution, use:

```console
$ timecraft replay c514937d-84e5-4696-919c-a09e96256b95
Hello, World!
```

The same WebAssembly module was executed, however the copy stored in the
registry was used.

Rather than make real system calls, the replay is sandboxed and
side-effect free. It leverages the deterministic nature of WebAssembly
module execution to achieve exactly the same execution path as the
original.