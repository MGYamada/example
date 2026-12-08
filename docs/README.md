# The example qrate

`example` is a sample quantum library for Qleisli, managed by qlirgo. It
extends the bundled `std` qrate with named gates, state preparations,
measurements, oracles, textbook algorithms, protocols and repetition codes.

## Modules

| Module | Contents | Guide |
| --- | --- | --- |
| [`gate`](../src/gate.qli) | `y`, `sx`, `sxdg`, `pauli`, `cz`, `cy`, `ch`, `ccz`, `fredkin` | [Gates](gates.md) |
| [`state`](../src/state.qli) | `init1`, `plus`, `minus`, `bell`, `bell_state`, `ghz3`, `zeros`, `uniform` | [States](states.md) |
| [`measurement`](../src/measurement.qli) | `measure_y`, `measure_bell`, `parity_xx`, `measure_z3`, `measure_all` | [States](states.md) |
| [`transform`](../src/transform.qli) | `hadamard`, `hadamard3`, `inverse_qft` | [Transforms](transforms.md) |
| [`register`](../src/register.qli) | `pack2`, `unpack2`, `pack3`, `unpack3` | [Transforms](transforms.md) |
| [`oracle`](../src/oracle.qli) | `mark2`, `linear2`, `reflect_zero2` | [Algorithms](algorithms.md) |
| [`algorithm`](../src/algorithm.qli) | `deutsch`, `bernstein_vazirani2`, `grover_step2`, `grover2`, `estimate_phase` | [Algorithms](algorithms.md) |
| [`protocol`](../src/protocol.qli) | teleportation, superdense coding, entanglement swapping | [Protocols](protocols.md) |
| [`code`](../src/code.qli) | three-qubit bit-flip and phase-flip codes | [Codes](codes.md) |
| [`contract`](../src/contract.qli) | exact Meanings | this page |
| [`conformance`](../src/conformance.qli) | implementations bound to their Meanings | this page |
| [`prelude`](../src/prelude.qli) | reexports of common names | this page |

A file `src/gate.qli` is the module `gate`. Another module imports from it
with `use gate::{cz, y};`. The bundled library is imported the same way, for
example `use std::gate::cnot;`. The names `id`, `x`, `z`, `t`, `cnot` and
`init0` come from the implicit `std::prelude`.

## Conventions

- An operation consumes its quantum owners and returns them in the order its
  documentation states. Nothing is discarded implicitly.
- A message or syndrome pair is (phase bit, parity bit) or (first parity,
  second parity). A printed result lists its bits in the order of the result
  type.
- The first leaf of a tuple is register coordinate zero. Coordinate zero has
  weight one in `std::transform::qft`.
- Gates state their exact phase. `gate::y` is `[[0, -i], [i, 0]]`, not a
  matrix equal to it up to a global phase.
- A phase oracle multiplies marked labels by -1. A reflection `2|s><s| - I`
  has the opposite sign on its distinguished state.

## How the library is verified

Three mechanisms cover different claims.

**Checking.** `qlirgo check` judges every declaration: types, linear
ownership, effects, sizes and capability requirements. The generic
declarations of `algorithm`, `transform::inverse_qft` and the sized functions
are judged as declared, without a chosen size or operation.

**Exact contracts.** `contract` declares Meanings. A Meaning states the
complete action of an operation, including phase and axis order, and contains
no gates. `conformance` requests `checked_op(implementation, Meaning)`, and
the native checker decides whether the two agree on every input. A wrong
implementation fails `qlirgo check` with a `contract` diagnostic. The bound
selection is listed below.

| Implementation | Meaning | Kind |
| --- | --- | --- |
| `gate::y` | `PauliY` | monomial table |
| `gate::sx` | `SqrtX` | reference program |
| `gate::sxdg` after `gate::sx` | `Identity` | inverse pair |
| `gate::ch` | `ControlledHadamard` | reference program |
| `oracle::reflect_zero2` | `ReflectZero2` | phase table |
| `register::unpack2` after `register::pack2` | `Identity2` | structural round trip |
| `transform::hadamard3` | `Hadamard3` | tensor product |

**Runnable examples.** Each annotated example in these guides is a complete
program. `qlirgo doc --test` runs it and compares the complete distribution
of results with the declared one. The declaration is an HTML comment above
the code block. It is visible in the Markdown source, and
`qlirgo doc --output-format=html` shows it on the generated page. An example
shows the behavior on its inputs. It is not a proof for all inputs.

`contract` also declares `PauliX`, `Hadamard` and `Hadamard2`. The composed
Meanings are built from them.

Operations outside the table above have no exact contract in this qrate.
Their evidence is checking plus the runnable examples.

## Limits in qlirgo 0.3.1

- `qlirgo test` reports `backend_unavailable`. QLT execution does not exist
  in this release.
- `qlirgo check` has a project-wide source-expansion limit of 1,000,000
  work units. Every conformance request and every instantiated generic
  spends part of it, so `conformance` binds a selection, not every operation.
- A runnable example has a limit of 100,000 work units and a call-depth
  limit. Sized generics run at small sizes only.
- The runnable-example profile does not execute `adjoint`, `power`,
  operation arguments or `checked_op`. `algorithm`, `inverse_qft` and
  `estimate_phase` therefore have no runnable example. The algorithm guide
  writes out the steps of the two-bit algorithms instead.
- A deterministic example can fail on a floating-point residual of order
  1e-33 in an outcome that is exactly zero. The guides use inputs without
  such a residual.

## Dependencies

qlirgo 0.3.1 has no dependency tables, registry or lockfile. This qrate
depends only on the bundled `std`, whose version is fixed by the toolchain.
A qrate cannot import `example` as a dependency in this release.
