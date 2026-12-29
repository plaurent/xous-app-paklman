# xous-app-paklman

Paklman — a maze game — as a standalone Xous app repository.

Consumed by [`xous-distro-pakl`](../xous-distro-pakl), which vendors it into a
xous-core checkout as `apps/paklman/`.

![Paklman running on a Precursor: a maze level with score and high score above, and level indicator at lower right](./assets/paklman.png)

## Building

```sh
cd ../xous-distro-pakl
./sync.sh /path/to/xous-core
cd /path/to/xous-core && cargo xtask app-image precursor
```

## Layout requirement

Like the other distro apps, this crate depends on xous-core by relative path
(`path = "../../services/gam"`, `../../libs/tls`, …) and must therefore be
checked out at **`<xous-core>/apps/paklman/`**. `sync.sh` handles that.

Building it as an independent workspace is not possible without rewriting every
path dependency to a git dependency, and Cargo only applies `[patch.crates-io]`
at the workspace root — so an out-of-tree app cannot patch xous-core for itself.
That constraint is why vendoring is used.

## TLS / networking

No networking. Uses `gam` and `trng`.
