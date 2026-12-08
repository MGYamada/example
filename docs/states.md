# States and measurements

The `state` module prepares named states in fresh owners, and `measurement`
adds instruments to the bundled `std::measurement`. Message bits are ordered
(phase bit, parity bit) in both modules.

| Function | Result |
| --- | --- |
| `init1()`, `plus()`, `minus()` | `\|1>`, `\|+>`, `\|->` in one owner |
| `bell()` | `(\|00> + \|11>)/sqrt(2)` as two owners |
| `bell_state(phase_bit, parity_bit)` | `(\|0, parity> + (-1)^phase \|1, not parity>)/sqrt(2)` |
| `ghz3()` | `(\|000> + \|111>)/sqrt(2)` as `((a, b), c)` |
| `zeros[n]()`, `uniform[n]()` | `\|0...0>` and the uniform superposition in an n-bit register |
| `measure_y(q)` | the Y eigenvalue as one bit |
| `measure_bell(left, right)` | the (phase bit, parity bit) of a Bell state |
| `parity_xx(a, b)` | the X(a)X(b) parity, returning both owners |
| `measure_z3(q)`, `measure_all[n](q)` | every bit of a nested triple or a register |

## Single-qubit states

`init1` measures as one in Z, and `minus` measures as one in X.

<!-- qlirgo-example {"id":"basis-states","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::readouts","bits":"101"} -->
```qli
use state::{init1, minus, plus};
use std::measurement::measure_x;

pub observe fn readouts() -> ((Bit, Bit), Bit) {
    ((measure_z(init1()), measure_x(plus())), measure_x(minus()))
}
```

## Bell states

The two owners of `bell` always agree in Z. Declare a distribution with the
`probabilities` key when an example has more than one outcome.

<!-- qlirgo-example {"id":"bell-correlation","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::correlated","probabilities":{"00":0.5,"11":0.5}} -->
```qli
use state::bell;

pub observe fn correlated() -> (Bit, Bit) {
    let (left, right) = bell();
    (measure_z(left), measure_z(right))
}
```

`measure_bell` inverts `bell_state`. Each of the four Bell states returns
its own two bits with probability one.

<!-- qlirgo-example {"id":"bell-basis","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::identified","bits":"0110"} -->
```qli
use measurement::measure_bell;
use state::bell_state;

pub observe fn identified() -> ((Bit, Bit), (Bit, Bit)) {
    let (a, b) = bell_state(0, 1);
    let (c, d) = bell_state(1, 0);
    (measure_bell(a, b), measure_bell(c, d))
}
```

<!-- qlirgo-example {"id":"bell-basis-both","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::identified","bits":"11"} -->
```qli
use measurement::measure_bell;
use state::bell_state;

pub observe fn identified() -> (Bit, Bit) {
    let (a, b) = bell_state(1, 1);
    measure_bell(a, b)
}
```

## Three owners

The three bits of a GHZ state agree.

<!-- qlirgo-example {"id":"ghz-correlation","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::correlated","probabilities":{"000":0.5,"111":0.5}} -->
```qli
use measurement::measure_z3;
use state::ghz3;

pub observe fn correlated() -> ((Bit, Bit), Bit) {
    let ((a, b), c) = ghz3();
    measure_z3(join(join(a, b), c))
}
```

## Measuring Y

`s` takes the plus state to `(|0> + i|1>)/sqrt(2)`, the +1 eigenstate of Y.
A further `z` gives the -1 eigenstate.

<!-- qlirgo-example {"id":"measure-y","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::eigenvalues","bits":"01"} -->
```qli
use measurement::measure_y;
use state::plus;
use std::gate::s;

pub observe fn eigenvalues() -> (Bit, Bit) {
    (measure_y(s(plus())), measure_y(z(s(plus()))))
}
```

## A parity measurement that keeps its owners

`bell()` is a +1 eigenstate of X tensor X, so `parity_xx` returns zero and
leaves the pair intact. The Z correlation is still there afterwards.

<!-- qlirgo-example {"id":"parity-xx","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::preserved","probabilities":{"000":0.5,"011":0.5}} -->
```qli
use measurement::parity_xx;
use state::bell;

pub observe fn preserved() -> (Bit, (Bit, Bit)) {
    let (a, b) = bell();
    let ((a, b), parity) = parity_xx(a, b);
    (parity, (measure_z(a), measure_z(b)))
}
```

## Registers

`zeros[n]` and `uniform[n]` prepare an n-bit register, and `measure_all[n]`
reads it. Coordinate zero of the register is the first printed bit.

<!-- qlirgo-example {"id":"register-zeros","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::cleared","bits":"00"} -->
```qli
use measurement::measure_all;
use state::zeros;

pub observe fn cleared() -> Bits<2> {
    measure_all[2](zeros[2]())
}
```

<!-- qlirgo-example {"id":"register-uniform","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::spread","probabilities":{"00":0.25,"01":0.25,"10":0.25,"11":0.25}} -->
```qli
use measurement::measure_all;
use state::zeros;
use transform::hadamard;

pub observe fn spread() -> Bits<2> {
    measure_all[2](hadamard[2](zeros[2]()))
}
```

`uniform[n]` packages that preparation. The runnable-example profile of
qlirgo 0.3.1 bounds the nesting depth of calls, so this example uses one bit.

<!-- qlirgo-example {"id":"register-uniform-one","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::coin","probabilities":{"0":0.5,"1":0.5}} -->
```qli
use measurement::measure_all;
use state::uniform;

pub observe fn coin() -> Bits<1> {
    measure_all[1](uniform[1]())
}
```
