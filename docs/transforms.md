# Transforms and registers

`transform` works on tuples and on sized registers. `register` converts
between the two shapes. A tuple `(Bit, Bit)` and a register `Bits<2>` are
distinct types, and the checker inserts no conversion between them.

| Function | Action |
| --- | --- |
| `hadamard[n](q)` | H on every coordinate of an n-bit register |
| `hadamard3(q)` | H on every leaf of `((a, b), c)` |
| `inverse_qft[n](q)` | the adjoint of `std::transform::qft[n]` |
| `pack2(q)`, `unpack2(q)` | `(Bit, Bit)` to `Bits<2>` and back |
| `pack3(q)`, `unpack3(q)` | `((Bit, Bit), Bit)` to `Bits<3>` and back |

The first tuple leaf becomes register coordinate zero. That coordinate has
weight one in `std::transform::qft`.

## Hadamard on a register

`hadamard[2]` takes the label `10` to a superposition with a sign on every
label whose first bit is one. A second application returns the label.

<!-- qlirgo-example {"id":"hadamard-involution","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::restored","bits":"10"} -->
```qli
use measurement::measure_all;
use register::pack2;
use transform::hadamard;

pub observe fn restored() -> Bits<2> {
    let register = pack2(join(x(init0()), init0()));
    measure_all[2](hadamard[2](hadamard[2](register)))
}
```

Pack a pair to use a register operation on it, then unpack the result. Here
an X-basis readout of each leaf recovers the original label.

<!-- qlirgo-example {"id":"hadamard-on-pair","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::x_basis","bits":"01"} -->
```qli
use register::{pack2, unpack2};
use std::measurement::measure_x;
use transform::hadamard;

pub observe fn x_basis() -> (Bit, Bit) {
    let pair = unpack2(hadamard[2](pack2(join(init0(), x(init0())))));
    let (a, b) = split(pair);
    (measure_x(a), measure_x(b))
}
```

## Three leaves

<!-- qlirgo-example {"id":"hadamard3-x-basis","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::x_basis","bits":"101"} -->
```qli
use std::measurement::measure_x;
use transform::hadamard3;

pub observe fn x_basis() -> ((Bit, Bit), Bit) {
    let (ab, c) = split(hadamard3(join(join(x(init0()), init0()), x(init0()))));
    let (a, b) = split(ab);
    ((measure_x(a), measure_x(b)), measure_x(c))
}
```

`pack3` and `unpack3` keep the order of the three leaves.

<!-- qlirgo-example {"id":"pack3-order","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::ordered","bits":"110"} -->
```qli
use measurement::measure_z3;
use register::{pack3, unpack3};

pub observe fn ordered() -> ((Bit, Bit), Bit) {
    measure_z3(unpack3(pack3(join(join(x(init0()), x(init0())), init0()))))
}
```

## The inverse Fourier transform

`inverse_qft[n]` is `adjoint(std::transform::qft[n])`. `qlirgo check` judges
its types, owners and effect. The runnable-example profile of qlirgo 0.3.1
does not execute operation transforms such as `adjoint`, so this page has no
runnable example for it. `qlirgo check` accepts the fragment below. It is
illustrative and is not run.

```qli
use std::transform::qft;
use transform::inverse_qft;

unitary fn round_trip(q: Q<Bits<3>>) -> Q<Bits<3>> {
    inverse_qft[3](qft[3](q))
}
```
