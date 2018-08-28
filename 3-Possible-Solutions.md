## Summary

The following solutions are discussed in more detail below.

1. Implement Python in Javascript / TypeScript
1. Transpile Existing Python Implementation to JS/TS
1. Compile Existing Python Implementation to Webassembly
1. Transpile Python Modules to JS/TS
1. Compile Python Modules to WASM
1. Use a Python-like Language
1. Platform Emulation
1. Interact With a Python "Server" Over a Socket/stdio

The easiest would probably be interacting with Python over the network/stdio.  However, it's probably the least efficient.

The following "possible" solutions are not options for a variety of reasons, including cross-compatibility issues.

* Ship native CPython
* Support Python Natively in the Browser
* CPython as a Node "Addon"

## Possible Solutions

#### Implement Python in Javascript / TypeScript

Either do this from scratch, build on an existing project, or use an existing project.

See: Batavia

#### Transpile Existing Python Implementation to JS/TS

...

See: ???

#### Compile Existing Python Implementation to Webassembly

[info on SO](https://stackoverflow.com/a/47739532)

See: Pyodide, MicroPython

#### Transpile Python Modules to JS/TS

Two approaches:
* pre-convert & ship JS
* ship (or GET) .py & convert in browser

See: Brython, Transcrypt

#### Compile Python Modules to WASM

* C -> WASM: [emscripten](http://emscripten.org)
* Python -> C: [Nuitka](https://nuitka.net/)
* Python -> C++: [ShedSkin](https://shedskin.readthedocs.io/en/latest/)
* leverage [Cython](http://cython.org/)?

See: ???

#### Use a Python-like Language

See: RapydScript

#### Platform Emulation

See: MicroPython

#### Interact With a Python "Server" Over a Socket/stdio

* every web app ever
* subprocesses

See: ???

## Rejected Solutions

#### Ship Native CPython

Reason Rejected: not cross-platform; not supported in browser

#### Support Python Natively in the Browser

Reason Rejected: not feasible

Essentially, [embed CPython](https://docs.python.org/3/c-api/intro.html#embedding-python) in the browser binary.  This is out of most of our hands.  Realistically, it's not going to happen.

The easiest would probably be interacting with Python over the network/stdio.  However, it's probably the least efficient.

#### CPython as a Node "Addon"

Reason Rejected: not cross-platform

In the Node.js world there's also the option of using [an "addon"](https://nodejs.org/api/addons.html) to expose Python.  CPython has a rich embedding story.  A Node module would be written in C which embeds the CPython runtime and wraps select parts in the format that Node understands.  That would be compiled to a platform-specific shared object file from which Node could import the exported wrappers.