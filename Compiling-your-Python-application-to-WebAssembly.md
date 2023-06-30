Python applications aren't compiled to WebAssembly. Rather, a Python interpreter (CPython)
is compiled to WebAssembly and interprets your Python application as it would normally.

Minor patches have been made to both the CPython interpreter and standard library to ensure
that applications are able to create POSIX style sockets. This enables Python applications to
create servers and connect to databases.

## Preparing Python

A pre-compiled Python interpreter and patched standard library are provided at
[**Actions** > **Python**](https://github.com/stealthrocket/timecraft/actions/workflows/python.yaml).
Click on the latest build, scroll down to **Artifacts**, and download the bundle 
(e.g. https://github.com/stealthrocket/timecraft/suites/13964277385/artifacts/778342884).

To build Python from scratch, see the instructions in the
[`./python`](https://github.com/stealthrocket/timecraft/tree/main/python) dir.

Note that we intend to upstream our patches at some stage.

## Running your application with Timecraft

### Preparing dependencies

It's recommended that you install your Python dependencies in a virtualenv:

```console
$ python3 -m venv env
$ source ./env/bin/activate
(env) $ pip install -r /path/to/requirements.txt
```

### Running Timecraft

The Python interpreter needs to know where dependencies are installed
and where the standard library ZIP is located.

Assuming both the interpreter (`python.wasm`) and standard library (`python311.zip`)
are located in the current directory, you can pass this information to the
interpreter like so:

```
$ export PYTHONHOME=env
$ export PYTHONPATH=python311.zip:$PYTHONHOME
```

You can now run your application:

```
$ timecraft run python.wasm main.py
```