---
description: The files a node runs, and how to check them.
---

# Get the release

A release is four files:

| File | What it is |
| --- | --- |
| `modulus-node-<version>.jar` | The node |
| `libzkfol_zinc_plus.so` | The proof verifier, a native library the node loads |
| `SHA256SUMS` | Checksums of the two files above |
| `MANIFEST.txt` | The commits, toolchain versions and verifier identifier the files were built from |

[Releases](../reference/releases.md) lists the current version and its checksums.

The release files are on the node repository's [releases page](https://github.com/Modulus-zkFOL/modulus-node/releases).

## Check the files

Put the four files in one directory and run:

```sh
sha256sum -c SHA256SUMS
```

Both lines must end in `OK`:

```
modulus-node-0.2.0-testnet.2.jar: OK
libzkfol_zinc_plus.so: OK
```

Then compare the two checksums in `SHA256SUMS` with the ones on the [Releases](../reference/releases.md) page. The first check shows that the files were not damaged in transit, and the second that they are the published files.

## What every node must share

Two nodes are on the same network only if all four of these match:

| | Value on the current chain |
| --- | --- |
| Network configuration | Built into the jar and selected with the `--testnet` flag |
| Genesis state digest | `396c9b7fadbc4e2f96ab3a86bdef133f82617bca22481e3231d4d8f40e53d8b402` |
| Verifier identifier | `zkfol-native:zkfol-statement-v2/zinc-plus-ad21f9e` |
| Network magic | `MOT2` |

The node prints the verifier identifier and the genesis digest when it starts, and [Start and check](start-and-check.md) shows the lines to look for.

## Building from source

The jar builds from the tagged commit with Java 8 and sbt. A second build from a fresh clone of the tag, on the same machine and toolchain, produced a byte-identical jar. The verifier library builds from the zkFOL Plus commit named in `MANIFEST.txt` with the Rust toolchain that repository pins. A library you build yourself reports the same identifier but has a different checksum, because the build is not byte reproducible. The network checks only the identifier. The node source is at [Modulus-zkFOL/modulus-node](https://github.com/Modulus-zkFOL/modulus-node) and the verifier source at [Modulus-zkFOL/zkFOL-Plus](https://github.com/Modulus-zkFOL/zkFOL-Plus), which fetches its backend from [Modulus-zkFOL/zinc-plus](https://github.com/Modulus-zkFOL/zinc-plus).
