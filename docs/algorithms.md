# Oracles and algorithms

`oracle` provides phase oracles and reflections on two bits. `algorithm`
provides textbook algorithms that take their oracle as a static operation
argument.

| Function | Action |
| --- | --- |
| `mark2[first, second](q)` | phase -1 on the label `(first, second)` |
| `linear2[first, second](q)` | phase oracle of `first*a xor second*b` |
| `reflect_zero2(q)` | `2\|00><00\| - I` |
| `deutsch[Oracle]()` | 0 for a constant predicate, 1 for a balanced one |
| `bernstein_vazirani2[Oracle]()` | the secret of a linear phase oracle |
| `grover_step2[Oracle](q)`, `grover2[Oracle]()` | one Grover iteration, and a search among four labels |
| `estimate_phase[n, U](target)` | n-bit phase estimation of an eigenstate of `U` |

A phase oracle multiplies marked labels by -1. A reflection `2|s><s| - I`
has the opposite sign on its distinguished state. The two conventions differ
by a global sign that becomes observable under coherent control.

## Calling a generic algorithm

An algorithm names the capability it needs from its operation argument. The
caller passes an operation, for example a specialized oracle. `qlirgo check`
accepts this fragment. It is illustrative and is not run.

```qli
use algorithm::grover2;
use oracle::mark2;

pub observe fn search() -> (Bit, Bit) {
    grover2[mark2[1, 0]]()
}
```

`qlirgo check` judges the generic declarations in `algorithm`: their types,
owners, effects and capability requirements. The runnable-example profile of
qlirgo 0.3.1 cannot bind an operation argument and does not execute `adjoint`
or `power`. The runnable examples below therefore write out the steps that
`deutsch`, `bernstein_vazirani2` and `grover2` package, using the same
oracles. `estimate_phase` combines `controlled(power(U, 2))` with
`inverse_qft` and has no runnable example in this release.

## Deutsch

One query separates a balanced predicate from a constant one. The phase
oracle of the balanced predicate f(x) = x is `z`.

<!-- qlirgo-example {"id":"deutsch-balanced","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::balanced","bits":"1"} -->
```qli
pub observe fn balanced() -> Bit {
    measure_z(h(z(h(init0()))))
}
```

## Bernstein-Vazirani

`linear2[1, 0]` is the phase oracle with the secret `10`. A Hadamard on each
bit before and after the single query returns the secret.

<!-- qlirgo-example {"id":"bernstein-vazirani","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::secret","bits":"10"} -->
```qli
use oracle::linear2;
use std::measurement::measure_z2;
use std::transform::hadamard2;

pub observe fn secret() -> (Bit, Bit) {
    measure_z2(hadamard2(linear2[1, 0](hadamard2(join(init0(), init0())))))
}
```

<!-- qlirgo-example {"id":"bernstein-vazirani-both","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::secret","bits":"11"} -->
```qli
use oracle::linear2;
use std::measurement::measure_z2;
use std::transform::hadamard2;

pub observe fn secret() -> (Bit, Bit) {
    measure_z2(hadamard2(linear2[1, 1](hadamard2(join(init0(), init0())))))
}
```

## Grover

Among four labels with one marked, a single iteration finds the marked label
with probability one. The iteration is the oracle followed by the reflection
about the uniform state.

<!-- qlirgo-example {"id":"grover-marked-10","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::found","bits":"10"} -->
```qli
use oracle::mark2;
use std::measurement::measure_z2;
use std::reflection::reflect_uniform2;
use std::transform::hadamard2;

pub observe fn found() -> (Bit, Bit) {
    let prepared = hadamard2(join(init0(), init0()));
    measure_z2(reflect_uniform2(mark2[1, 0](prepared)))
}
```

<!-- qlirgo-example {"id":"grover-marked-01","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::found","bits":"01"} -->
```qli
use oracle::mark2;
use std::measurement::measure_z2;
use std::reflection::reflect_uniform2;
use std::transform::hadamard2;

pub observe fn found() -> (Bit, Bit) {
    let prepared = hadamard2(join(init0(), init0()));
    measure_z2(reflect_uniform2(mark2[0, 1](prepared)))
}
```

`reflect_zero2` between two layers of Hadamards is the same reflection about
the uniform state. With the oracle for `00` the search returns `00`.

<!-- qlirgo-example {"id":"grover-reflect-zero","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::found","bits":"00"} -->
```qli
use oracle::{mark2, reflect_zero2};
use std::measurement::measure_z2;
use std::transform::hadamard2;

pub observe fn found() -> (Bit, Bit) {
    let marked = mark2[0, 0](hadamard2(join(init0(), init0())));
    measure_z2(hadamard2(reflect_zero2(hadamard2(marked))))
}
```
