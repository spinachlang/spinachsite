---
sidebar_position: 8
---
# Imports

Spinach files can import each other, Python-style. A library file declares its
public names with `export`; importers use `import`, `import ... as`, and
`from ... import`.

## Library file: `bell.sph`

```spinach
export : [bell_pair, q0, q1]     # the public names (like Python's __all__)

q0 : q 0
q1 : q 1
bell_pair : H | FCX(q1)
secret : X | X                  # declared but not exported
```

An imported file contributes only its **declarations** — its actions are not
executed (the `if __name__ == "__main__"` idiom of Python). `export : *`
exports everything; a file without `export` exports everything too.

## Import forms

```spinach
import bell                    # use as bell.bell_pair, bell.q0, ...
import bell as b               # alias: b.bell_pair
import utils.helpers as h      # dotted module path + alias
from bell import bell_pair     # use bell_pair directly
from bell import q0 as first   # per-name alias
from utils.helpers import *    # all exported names
```

Dotted names work everywhere a plain name does — action targets, gate
arguments, list items, pipeline references (including `<-`), and condition
bits:

```spinach
import bell as b

b.q0 -> b.bell_pair            # pipeline from the module
b.q0 -> b.bell_pair <-         # its adjoint
0 -> CX(b.q1)                  # module qubit as gate argument
grp : [b.q0, 1]
grp -> H
```

## The bundled standard library

Spinach ships a small standard library in `spinachlang/stdlib`, always on the
module path (after your own files and `SPINACH_PATH`, so you can shadow it):

```spinach
from bell import bell       # Bell pair:        1 -> bell(0)
from ghz import ghz3        # GHZ-3:            0 -> ghz3(1, 2)
from qft import qft2        # 2-qubit QFT:      0 -> qft2(1)
from adder import adder2    # ripple-carry adder:  qs -> CIRCBOX(adder2)
from compare import lt2     # less-than flag:      qs -> CIRCBOX(lt2)
```

See [Standard library](stdlib.md) for the full list, the qubit layouts and usage
examples.

Write your own library files the same way: declare pipelines with parameters
(see [Gate pipelines](pipeline.md)) and list the public names in `export`.

## Module search path

Module `a.b.c` is resolved, in order, against:

1. the directory of the importing file (`a/b/c.sph`, or package `a/b/c/__init__.sph`)
2. the current working directory
3. each colon-separated entry of the `SPINACH_PATH` environment variable
4. the bundled standard library (`spinachlang/stdlib`)

Modules are loaded once per compilation; circular imports are an error.

## Errors

- `cannot find module 'x' (searched: ...)`
- `circular import: a -> b -> a`
- `module 'bell' does not export 'secret' (exported: bell_pair, q0, q1)`
- `module 'bell' has no attribute 'nope'`
- `name 'q0' is declared more than once` (import colliding with a local name)

## Notes

- Imported qubits/bits live in the same circuit registers as the importer, so
  libraries that need isolation should use named registers (`q0 : q mylib 0`).
- `export` in the main file is allowed and has no effect.
