# example

A sample [Qleisli](https://github.com/MGYamada/Qleisli) qrate managed by
[qlirgo](https://github.com/MGYamada/qlirgo). It is a small quantum library
in the style of the bundled `std`: gates, state preparations, measurements,
oracles, textbook algorithms, protocols and repetition codes, with exact
contracts and runnable documentation.

## Requirements

- qlirgo 0.3.1, which bundles qlilint, qlifmt and qlidoc
- the matching Qleisli 0.3.1 native checker, selected with `QLEISLI_KERNEL`

Follow the [qlirgo installation notes](https://github.com/MGYamada/qlirgo#installation),
then select the checker.

```sh
export QLEISLI_KERNEL=/absolute/path/to/matching/qleisli-kernel
```

## Layout

| Path | Role |
| --- | --- |
| `Qlirgo.toml` | schema 2 manifest: name, version, edition and the three roots |
| `src/` | library modules, one `.qli` file per module |
| `docs/` | guides with runnable examples, starting at [docs/README.md](docs/README.md) |
| `tests/` | declared QLT root, see [tests/README.md](tests/README.md) |
| `lint.json` | explicit lint policy for `qlirgo lint` |
| `.github/workflows/ci.yml` | continuous integration on GitHub Actions |

## Commands

Run these in the qrate root.

```sh
qlirgo metadata
qlirgo check
qlirgo build
qlirgo fmt --check
qlirgo lint --lint-config lint.json --deny-warnings --deny-unmatched-scopes
qlirgo doc --output-format=html
qlirgo doc --test
```

`qlirgo check` decides the exact contract checks in `src/conformance.qli`.
`qlirgo doc --test` runs every annotated example under `docs/`.
`qlirgo test` fails with `backend_unavailable` in qlirgo 0.3.1, because QLT
execution is not implemented.

Generated output goes to `target/`, which is ignored by Git.

The lint policy is never discovered. Pass `lint.json` explicitly. It sets
every rule of the groups `complexity`, `idiom` and `resource` to a warning.
Most of these rules are off by default.

## Continuous integration

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on pushes to
`main`, on pull requests and on manual dispatch. On Linux x86_64 it installs
the qlirgo 0.3.1 bundle and the matching Qleisli checker from their GitHub
releases, then runs the commands above and confirms that the working tree is
unchanged.

Every external input is fixed in the workflow file. The action is pinned to
a commit, and each archive is verified against a SHA-256 digest before it is
extracted. To change the toolchain, update a version and its digest together
from the `SHA256SUMS` of the matching release.

## Using the library

A module is addressed by its file name. Inside this qrate, a new module
imports library names as follows.

```qli
use gate::cz;
use state::bell;

pub isometry fn bell_with_phase() -> (Q<Bit>, Q<Bit>) {
    let (left, right) = bell();
    cz(left, right)
}
```

qlirgo 0.3.1 has no dependency mechanism, so another qrate cannot import
`example` yet. See [docs/README.md](docs/README.md) for the module map, the
conventions and the verification model.

## Repository

This repository uses the SHA-256 object format.

```sh
git rev-parse --show-object-format
```

The command prints `sha256`.

### Object format for external qrates (draft)

This is a draft policy of this sample. qlirgo 0.3.1 does not enforce it.

A tag name can be moved, so the fixed identity of a Git revision is its
commit ID. That ID fixes the content only as strongly as its hash function
resists collisions. Practical collision attacks on SHA-1 exist. Git detects
the known attack patterns, but a SHA-1 commit ID is not collision-resistant
by design.

1. **Git is the source of a version: SHA-256 is required.** When a qrate
   offers a version through Git, so that a tag and its commit are what a
   consumer takes as that version, the repository must use the SHA-256
   object format. Create it with `git init --object-format=sha256`.
2. **Otherwise: SHA-1 is permitted, and still not recommended.** When Git is
   not the source of a version, the repository may use SHA-1. The version
   must then be managed outside Git, by qlirgo itself, under an identity
   computed with SHA-256 or a stronger hash. The Git commit ID is not the
   identity of the version in this case.

This repository uses SHA-256, so it meets the first rule.

qlirgo already computes an identity of the second kind. `qlirgo build`
reports `input_id`, a SHA-256 identity of `Qlirgo.toml` and the declared
`src`, `tests` and `docs` roots.

```sh
qlirgo build --format=json
```

The value is `result.input_id`. It does not depend on Git or on the location
of the checkout. A change to the manifest version or to a file under a
declared root changes it. A change to a file outside them, such as this
README, does not. qlirgo 0.3.1 has no command that publishes or consumes a
version, so neither rule is checked by a tool yet.

Git selects the object format when the repository is created, and a clone
keeps it. A repository cannot change its format without rewriting every
object ID, and Git does not fetch or push between repositories of different
formats. Check that your host and CI support SHA-256. On GitHub Actions,
`actions/checkout` supports it from v7.

## License

Copyright 2026 Qleisli Project Contributors. First-party code and documentation
use [Apache-2.0](LICENSE). See [NOTICE](NOTICE) for attribution.
