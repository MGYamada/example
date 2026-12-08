# Tests root

`Qlirgo.toml` declares this directory as the `[tests]` root for QLT files.

qlirgo 0.3.1 has no QLT backend. `qlirgo test` validates the qrate and then
fails with `backend_unavailable`. This qrate therefore keeps no `.qlt` file,
and its verification lives in two other places.

- `src/conformance.qli` holds exact contract checks. `qlirgo check` and
  `qlirgo build` decide them.
- `docs/` holds runnable examples. `qlirgo doc --test` runs each one and
  compares the complete result distribution.
