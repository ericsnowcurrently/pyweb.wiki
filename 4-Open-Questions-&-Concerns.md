### Summary

1. general
1. interop
1. runtime
1. modules
1. Python server

### General

* web vs. not web

### Interop

* prior art: Jython, IronPython
* how to expose Python in JS/TS?
  * "py" JS module: `.exec(src: string): any`
  * "py" JS module: `.run(argv, ...)`  (a la subprocess)
  * "py" JS module: `.import(module: string): Module` (expose module attrs to JS)
  * native JS modules / objects
  * ...
* how to expose JS/TS in Python?
  * "js" (or "ts") Python module to expose JS globals
  * "js" Python module: `.require(module)` (expose JS module to Python)
  * ...

### Runtime

* what part of runtime is unsupported?
  * subinterpreters?
  * threads?
  * subprocesses?
* performance penalty (over native JS/WASM)

### Modules

* what stdlib modules are unavailable?
* .py/extension import won't work without adding an importer that can handle JS sandbox
* how to provide stdlib?
  * pre-build into Python runtime (i.e. frozen/builtin)
  * ship zipped along with Python (.py only)
* how to support Python (.py) modules?
  * pre-build into Python runtime (i.e. frozen)
  * ship zipped along with Python (.py only)
* how to support extension modules?
  * pre-build into Python runtime (i.e. builtin)
  * transpile to JS
  * compile to WASM
  
### Python Server

* interact via socket vs. stdio
* lifecycle management (e.g. launch; don't leak processes)
* JS/TS API
* Python API
