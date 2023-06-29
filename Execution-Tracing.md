Timecraft can generate traces from the record of execution. These traces weren't emitted
during execution, they are generated after the fact.

# System Call Tracing

To show a trace of [WASI](https://wasi.dev/) system calls made by the WebAssembly module, use:

```console
$ timecraft run --trace <MODULE>
```

This is similar to the [`strace`](https://man7.org/linux/man-pages/man1/strace.1.html) tool
on Linux.

To show a trace of WASI system calls made by a process that was running in the past, use:

```console
$ timecraft replay --trace <ID>
```

# Network Tracing

TODO