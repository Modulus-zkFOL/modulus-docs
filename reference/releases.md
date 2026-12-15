---
description: Published releases of the Modulus testnet node, with checksums and what changed.
---

# Releases

A release is the node's jar, the verifier library, `SHA256SUMS` and `MANIFEST.txt`. See [Get the release](../node/get-the-release.md) for how to check the files.

## 0.2.0-testnet.2

This is the current release. The rules for a valid block are the same as in `0.2.0-testnet.1`, so a node can be upgraded in place by following [Upgrade](../node/upgrade.md).

| File | SHA-256 |
| --- | --- |
| `modulus-node-0.2.0-testnet.2.jar` | `405f44587890b3ca4767a660746145cb2d2ead2fd0f95601b8736233331d34c7` |
| `libzkfol_zinc_plus.so` | `75feb68314c9cb3df50ca87d450bef37b730b3e3dd8644e0620465675387550c` |

The verifier library is the same file as in `0.2.0-testnet.1`.

Changes since `0.2.0-testnet.1`:

* The built-in miner sends each solution once. It used to send the same solution several times, and a solution that arrived too late crashed the component that prepares blocks. A late solution is now refused.
* A node announces a block it has mined after it has stored the block. Previously the announcement went out first, and other nodes often received the block's contents 10 seconds or more after its header, on a chain with a 10 second block interval.
* A mining node can start on a chain that holds a single block.
* A proof sent beside its transaction is requested once. After a spend with predicate version 2 or contract version 5, nodes of the first release keep asking each other for that proof every 10 seconds until they are restarted.

The table compares the two releases with three nodes mining on one machine. The columns come from separate runs. The first release was measured over 110 block heights, and the second over 238 heights in a rehearsal of its own files from an empty chain.

| | 0.2.0-testnet.1 | 0.2.0-testnet.2 |
| --- | --- | --- |
| Heights with a competing block | 53 of 110 | 0 of 238 |
| Deepest reorganisation | 6 blocks | None |
| Median time for a block to reach another node | 20 seconds | 0.06 seconds |
| Average time between blocks | 17.9 seconds | 8.6 seconds |
| Requests for one proof sent beside its transaction | 283 by one node in 47 minutes | 1 by each node that did not hold it |

In the second run the difficulty had been set while one node mined alone, so blocks first came faster than the 10 second target. After the next adjustment they came 11 seconds apart on average. The machine is described in [Status and limits](../overview/status-and-limits.md#how-the-figures-were-measured).

## 0.2.0-testnet.1

The first release for the testnet's second chain.

| File | SHA-256 |
| --- | --- |
| `modulus-node-0.2.0-testnet.1.jar` | `35435ec1ac9815379f3aaa65810a7184f1479d86173da82f007ea7938e32daf8` |
| `libzkfol_zinc_plus.so` | `75feb68314c9cb3df50ca87d450bef37b730b3e3dd8644e0620465675387550c` |

What it introduced:

* the testnet's second chain, with a new verifier that reads the current statement format, network magic `MOT2`, and contracts valid from the first block
* box contracts, which lock a box by a rule about the spending transaction and can ask who signed
* rejection of malformed proofs, so that a proof built to exhaust the verifier is refused and the node keeps running
* a synchronisation fix for a mining node that could be left on a fork of its own

With more than one node mining, this release produces many competing blocks, and after a version 2 or version 5 spend its nodes keep re-sending that proof to each other. Use `0.2.0-testnet.2`.

## Pinned versions

| | |
| --- | --- |
| Verifier identifier | `zkfol-native:zkfol-statement-v2/zinc-plus-ad21f9e` |
| Scala | 2.12.20 |
| Java used for the build | OpenJDK 1.8.0 |
| Rust toolchain for the verifier | 1.91.0 |

`MANIFEST.txt` in each release records the exact commits the files were built from.
