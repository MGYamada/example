# Protocols

`protocol` builds three protocols from a shared Bell pair. Message bits are
ordered (phase bit, parity bit), as in `state::bell_state`,
`measurement::measure_bell` and `gate::pauli`.

| Function | Result |
| --- | --- |
| `teleport(input)` | `((phase, parity), receiver)` with the input state on the receiver |
| `teleport_through(input, sender, receiver)` | the same through a pair the caller supplies |
| `dense_encode(phase_bit, parity_bit, half)` | the encoded half of a Bell pair |
| `dense_decode(half, partner)` | the two encoded bits |
| `dense_round_trip(phase_bit, parity_bit)` | the same two bits through a fresh pair |
| `swap_entanglement()` | `((phase, parity), (left, right))` with the outer owners in `bell()` |

Each description is the intended ideal instrument. The types state which
owners are consumed and returned. They do not prove the protocol correct.

## Teleportation

The sender measures the input together with one half of a Bell pair. The
receiver applies the Pauli correction selected by the two message bits. Here
the input is one. All four messages are equally likely, and the receiver
reads one for each of them.

<!-- qlirgo-example {"id":"teleport-one","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::transferred","probabilities":{"001":0.25,"011":0.25,"101":0.25,"111":0.25}} -->
```qli
use protocol::teleport;

pub observe fn transferred() -> ((Bit, Bit), Bit) {
    let (message, receiver) = teleport(x(init0()));
    (message, measure_z(receiver))
}
```

A basis state cannot show a missing phase correction. The minus state can:
measured in X, the receiver reads one for every message.

<!-- qlirgo-example {"id":"teleport-minus","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::transferred","probabilities":{"001":0.25,"011":0.25,"101":0.25,"111":0.25}} -->
```qli
use protocol::teleport;
use std::measurement::measure_x;

pub observe fn transferred() -> ((Bit, Bit), Bit) {
    let (message, receiver) = teleport(h(x(init0())));
    (message, measure_x(receiver))
}
```

## Superdense coding

One qubit carries two ordinary bits when sender and receiver share a Bell
pair in advance.

<!-- qlirgo-example {"id":"dense-coding","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::received","bits":"0111"} -->
```qli
use protocol::dense_round_trip;

pub observe fn received() -> ((Bit, Bit), (Bit, Bit)) {
    (dense_round_trip(0, 1), dense_round_trip(1, 1))
}
```

The two halves can travel separately between encoding and decoding.

<!-- qlirgo-example {"id":"dense-coding-steps","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::received","bits":"11"} -->
```qli
use protocol::{dense_decode, dense_encode};
use state::bell;

pub observe fn received() -> (Bit, Bit) {
    let (half, partner) = bell();
    dense_decode(dense_encode(1, 1, half), partner)
}
```

## Entanglement swapping

Two Bell pairs become one pair between their outer owners. The message is
uniform, and a Bell measurement of the outer pair reads `00` every time.

<!-- qlirgo-example {"id":"entanglement-swapping","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::connected","probabilities":{"0000":0.25,"0100":0.25,"1000":0.25,"1100":0.25}} -->
```qli
use measurement::measure_bell;
use protocol::swap_entanglement;

pub observe fn connected() -> ((Bit, Bit), (Bit, Bit)) {
    let (message, (left, right)) = swap_entanglement();
    (message, measure_bell(left, right))
}
```
