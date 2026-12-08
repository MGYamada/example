# Repetition codes

`code` stores one logical qubit in three owners, `((a, b), c)`, and corrects
one error of the protected kind.

| Function | Action |
| --- | --- |
| `encode_bit_flip(q)` | `alpha\|000> + beta\|111>` |
| `recover_bit_flip(q)` | measure both Z parities and undo one X error |
| `decode_bit_flip(q)` | `(logical, (b, c))`, with both auxiliaries zero on a code state |
| `encode_phase_flip(q)`, `recover_phase_flip(q)`, `decode_phase_flip(q)` | the same against one Z error |

Recovery returns the syndrome as (first parity, second parity). `(0, 0)`
reports no error, `(1, 0)` an error on `a`, `(1, 1)` on `b` and `(0, 1)` on
`c`. Recovery assumes ideal operations and at most one error. Two errors
produce a logical error.

## A bit flip on the middle owner

The logical state is plus. An `x` on `b` gives the syndrome `11`. After
recovery and decoding, the logical owner reads zero in X and both
auxiliaries read zero in Z.

<!-- qlirgo-example {"id":"bit-flip-middle","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::repaired","bits":"11000"} -->
```qli
use code::{decode_bit_flip, encode_bit_flip, recover_bit_flip};
use std::measurement::measure_x;

pub observe fn repaired() -> ((Bit, Bit), (Bit, (Bit, Bit))) {
    let (ab, c) = split(encode_bit_flip(h(init0())));
    let (a, b) = split(ab);
    let damaged = join(join(a, x(b)), c);
    let (repaired, syndrome) = recover_bit_flip(damaged);
    let (logical, (b, c)) = decode_bit_flip(repaired);
    (syndrome, (measure_x(logical), (measure_z(b), measure_z(c))))
}
```

Without an error the syndrome is `00` and the state is untouched.

<!-- qlirgo-example {"id":"bit-flip-clean","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::untouched","bits":"00100"} -->
```qli
use code::{decode_bit_flip, encode_bit_flip, recover_bit_flip};

pub observe fn untouched() -> ((Bit, Bit), (Bit, (Bit, Bit))) {
    let (repaired, syndrome) = recover_bit_flip(encode_bit_flip(x(init0())));
    let (logical, (b, c)) = decode_bit_flip(repaired);
    (syndrome, (measure_z(logical), (measure_z(b), measure_z(c))))
}
```

## A phase flip on the last owner

The phase-flip code is the bit-flip code between two layers of Hadamards. A
`z` on `c` gives the syndrome `01`. The logical plus state survives.

<!-- qlirgo-example {"id":"phase-flip-last","edition":"2026","expect":"run","files":["demo.qli"],"entry":"demo::repaired","bits":"01000"} -->
```qli
use code::{decode_phase_flip, encode_phase_flip, recover_phase_flip};
use std::measurement::measure_x;

pub observe fn repaired() -> ((Bit, Bit), (Bit, (Bit, Bit))) {
    let (ab, c) = split(encode_phase_flip(h(init0())));
    let damaged = join(ab, z(c));
    let (repaired, syndrome) = recover_phase_flip(damaged);
    let (logical, (b, c)) = decode_phase_flip(repaired);
    (syndrome, (measure_x(logical), (measure_z(b), measure_z(c))))
}
```
