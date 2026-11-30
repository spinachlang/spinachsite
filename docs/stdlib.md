---
sidebar_position: 9
---

# Standard library

Spinach ships ready-made algorithm modules in `spinachlang/stdlib`. They are always on the
module path (see [Imports](imports.md)), so you can `from` them directly — no setup — and you
can shadow them with your own files of the same name.

## bell — Bell pair

```spinach
from bell import bell

alice : q 0
bob : q 1
alice -> bell(bob)    # H on alice, then CNOT from alice to bob
```

## ghz — GHZ state

```spinach
from ghz import ghz3

q0 : q 0
q1 : q 1
q2 : q 2
q0 -> ghz3(q1, q2)    # (|000> + |111>) / sqrt(2)
```

## qft — Quantum Fourier Transform

```spinach
from qft import qft2

q0 : q 0
q1 : q 1
q0 -> qft2(q1)        # 2-qubit QFT; q0 is the least significant qubit, q1 the most significant
```

## adder — quantum addition

`adder` provides a one-bit `full_adder` and ripple-carry `adder2`, `adder3`, `adder4`.
They are plain pipelines over qubit indices, so you run them with `CIRCBOX` on a qubit list.

`full_adder` takes `[a, b, cin, cout]`; the sum lands in `b` and the carry in `cout`:

```spinach
from adder import full_adder

a  : q 0
b  : q 1
ci : q 2
co : q 3
qs : [a, b, ci, co]

a -> X
b -> X
qs -> CIRCBOX(full_adder)    # 1 + 1 + 0 = 2: b becomes 0, co becomes 1
```

`adderN` takes `[a_0..a_{N-1}, b_0..b_{N-1}, c_0..c_{N-1}, cout]`, where index 0 is the
**most significant** bit. `c_{N-1}` is the carry-in, `cout` the carry-out, and `b` becomes
the sum. The other `c` qubits and `cout` must start in `|0>`:

```spinach
from adder import adder2

a0 : q 0
a1 : q 1
b0 : q 2
b1 : q 3
c0 : q 4
c1 : q 5
co : q 6
qs : [a0, a1, b0, b1, c0, c1, co]

a0 -> X                  # a = 2 (10)
b1 -> X                  # b = 1 (01)
qs -> CIRCBOX(adder2)    # a + b = 3: b becomes 3 (11), co stays 0
```

## compare — equality and less-than flags

`compare` provides `eq2, eq3, eq4` (flag = 1 when `x == y`) and `lt2, lt3, lt4`
(flag = 1 when `x < y`).

`eqN` / `ltN` take `[x_0..x_{N-1}, y_0..y_{N-1}, flag, ancillas...]` — `eqN` needs `N-1`
ancillas, `ltN` needs `N+2`, all starting in `|0>`. Index 0 is the most significant bit.
`x` and `y` are preserved (and the ancillas return to `|0>`), and `flag` becomes 1
exactly when the comparison holds. The flag is a normal qubit, so you can measure it and branch on it:

```spinach
from compare import lt2

x0 : q 0
x1 : q 1
y0 : q 2
y1 : q 3
f  : q 4
aa : q 5
t  : q 6
u0 : q 7
u1 : q 8
b  : b 0
qs : [x0, x1, y0, y1, f, aa, t, u0, u1]

x0 -> X          # x = 2 (10)
y0 -> X
y1 -> X          # y = 3 (11)
qs -> CIRCBOX(lt2)   # x < y, so f becomes 1
f -> M(b)
x0 -> Z if b     # runs because f was 1
```

## Writing your own

Any `.sph` file with an `export : [...]` list is a library module — see
[Imports](imports.md#the-bundled-standard-library). The bundled modules themselves are
short, so `spinachlang/stdlib/*.sph` doubles as a set of examples.
