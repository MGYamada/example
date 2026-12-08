# Gates

The `gate` module adds phase-fixed gates to the bundled `std::gate`. Each
example below is a complete program. `qlirgo doc --test` checks it, runs it
and compares the measured bits with the annotation.

| Function | Action | Result order |
| --- | --- | --- |
| `y(q)` | Pauli Y: `Y\|0> = i\|1>`, `Y\|1> = -i\|0>` | the owner |
| `sx(q)`, `sxdg(q)` | square root of X and its inverse | the owner |
| `pauli(phase_bit, parity_bit, q)` | `Z^phase X^parity`, selected by ordinary bits | the owner |
| `cz(a, b)` | phase -1 on `\|11>` | `(a, b)` |
| `cy(control, target)`, `ch(control, target)` | controlled Y, controlled Hadamard | `(control, target)` |
| `ccz(a, b, c)` | phase -1 on `\|111>` | `((a, b), c)` |
| `fredkin(control, a, b)` | controlled SWAP | `(control, (a, b))` |

## Pauli Y and its phase

`y` flips a basis bit, as `x` does. The two gates differ in phase. On the plus
state, `x` changes nothing and `y` gives the minus state up to a global
phase. An X-basis measurement tells them apart.

<!-- qlirgo-example {"id":"y-flips-zero","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::flip","bits":"1"} -->
```qli
use gate::y;

pub observe fn flip() -> Bit {
    measure_z(y(init0()))
}
```

<!-- qlirgo-example {"id":"y-relative-phase","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::plus_to_minus","bits":"1"} -->
```qli
use gate::y;
use std::measurement::measure_x;

pub observe fn plus_to_minus() -> Bit {
    measure_x(y(h(init0())))
}
```

## Square root of X

Two applications of `sx` are one `x`. A single application sends zero to
`(|0> - i|1>)/sqrt(2)` up to a global phase, the -1 eigenstate of Y. Its
inverse `sxdg` gives the +1 eigenstate instead.

<!-- qlirgo-example {"id":"sx-twice","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::twice","bits":"1"} -->
```qli
use gate::sx;

pub observe fn twice() -> Bit {
    measure_z(sx(sx(init0())))
}
```

<!-- qlirgo-example {"id":"sx-y-eigenstates","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::eigenvalues","bits":"10"} -->
```qli
use gate::{sx, sxdg};
use measurement::measure_y;

pub observe fn eigenvalues() -> (Bit, Bit) {
    (measure_y(sx(init0())), measure_y(sxdg(init0())))
}
```

## Controlled gates

A Hadamard on each side of the second owner turns `cz` into `cnot`.

<!-- qlirgo-example {"id":"cz-as-cnot","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::flip_target","bits":"11"} -->
```qli
use gate::cz;

pub observe fn flip_target() -> (Bit, Bit) {
    let (control, target) = cz(x(init0()), h(init0()));
    (measure_z(control), measure_z(h(target)))
}
```

On the control-one branch `cy` acts on its target as `y`. A target in the plus
state therefore leaves in the minus state, where `cnot` would have left it
unchanged.

<!-- qlirgo-example {"id":"cy-on-plus","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::controlled_y","bits":"11"} -->
```qli
use gate::cy;
use std::measurement::measure_x;

pub observe fn controlled_y() -> (Bit, Bit) {
    let (control, target) = cy(x(init0()), h(init0()));
    (measure_z(control), measure_x(target))
}
```

`ch` applies a Hadamard to the target when the control is one. A second
Hadamard on the target then returns it to zero.

<!-- qlirgo-example {"id":"ch-on-one","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::controlled","bits":"10"} -->
```qli
use gate::ch;

pub observe fn controlled() -> (Bit, Bit) {
    let (control, target) = ch(x(init0()), init0());
    (measure_z(control), measure_z(h(target)))
}
```

## Three owners

`ccz` between two Hadamards on its third owner is a Toffoli gate. Here both
controls are one, so the third bit flips.

<!-- qlirgo-example {"id":"ccz-as-toffoli","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::flip_third","bits":"111"} -->
```qli
use gate::ccz;

pub observe fn flip_third() -> ((Bit, Bit), Bit) {
    let ((a, b), c) = ccz(x(init0()), x(init0()), h(init0()));
    ((measure_z(a), measure_z(b)), measure_z(h(c)))
}
```

`fredkin` exchanges its two targets when the control is one and leaves them
alone when it is zero.

<!-- qlirgo-example {"id":"fredkin-swaps","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::swapped","bits":"101"} -->
```qli
use gate::fredkin;

pub observe fn swapped() -> (Bit, (Bit, Bit)) {
    let (control, (a, b)) = fredkin(x(init0()), x(init0()), init0());
    (measure_z(control), (measure_z(a), measure_z(b)))
}
```

<!-- qlirgo-example {"id":"fredkin-idle","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::unchanged","bits":"010"} -->
```qli
use gate::fredkin;

pub observe fn unchanged() -> (Bit, (Bit, Bit)) {
    let (control, (a, b)) = fredkin(init0(), x(init0()), init0());
    (measure_z(control), (measure_z(a), measure_z(b)))
}
```

## Gates selected by ordinary bits

`pauli` reads two ordinary bits and applies the selected gates. The bits can
be constants, as here, or measurement results, as in the
[protocols](protocols.md).

<!-- qlirgo-example {"id":"pauli-parity","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::selected","bits":"10"} -->
```qli
use gate::pauli;

pub observe fn selected() -> (Bit, Bit) {
    (measure_z(pauli(0, 1, init0())), measure_z(pauli(1, 0, init0())))
}
```
