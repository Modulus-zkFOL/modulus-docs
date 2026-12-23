---
description: What the testnet is, what has been run, and what has not been done yet.
---

# Status and limits

## What the testnet is

The Modulus testnet exists to test the node, the verifier and the contract model. Do not rely on it continuing in its current form.

| | |
| --- | --- |
| Coins | Testnet coins have no value. There is no genesis distribution and no founders' reward. |
| Restarts | The chain can be restarted from genesis. This has happened once, and the current chain is the testnet's second. It may happen again. |
| Audit | The software has not been audited. An external audit is in progress, and until it is complete the guarantees described on these pages are unreviewed. |
| Privacy | The proofs are not zero-knowledge. Zinc+, the proof system in use, does not hide the witness, and a proof can reveal part of it. Treat anything you put in a witness as public. The node depends only on proofs being sound. |
| Formats | The proposition formats are not frozen. A change to them would come with a new chain. |

## What has been run

Each of the following was run on the testnet's configuration, from an empty chain:

* nodes validating and mining from the first block, on OpenJDK 8, and one validating node on OpenJDK 21
* ordinary wallet payments
* predicate boxes spent in each of the three ways a proof can travel, with a tampered proof and an empty proof refused against the same box first
* the ownership, signed box and escrow contracts end to end, including the spends each must refuse (29, 27 and 76 checks, all with the expected result)
* malformed proofs submitted to a validating node and to a mining node, which refused each one and kept running
* a node started with an empty data directory catching up with the chain, proofs sections included
* nodes stopped and started again on their data directories
* three nodes mining at once

The vesting contract was run end to end on a local development network with the same verifier (81 checks, all with the expected result).

## What has not been done

| Not yet tested | Detail |
| --- | --- |
| More than one machine | Every rehearsal ran several nodes on a single machine. Behaviour across a real network with real latency has not been measured. |
| Load | No rehearsal filled blocks with transactions or with predicate spends. |
| A long run | No rehearsal ran much past a thousand blocks. |
| Other platforms | The verifier library is built only for Linux on x86_64, and no Docker image is published. |
| Seed nodes | There are none yet, so operators exchange addresses directly. |

## How the figures were measured

Every figure on these pages, apart from the research pages, comes from rehearsals on a single cloud machine with an Intel Xeon processor (4 cores at 2.3 to 2.8 GHz), about 15 GB of memory, Linux 6.18 and OpenJDK 1.8.0. Several nodes shared that machine, so the timings were taken under that load. Expect different figures on other hardware and on a network of separate machines.

## Known limits of the contract model

* A contract's proof covers a single row of facts, so a rule cannot sum over an unknown number of outputs.
* A rule can require that a spend happens at or after a given height. It cannot yet require that a spend happens before a given height.
* A contract's proof is bound only to the facts its descriptor lists. This lets a fee output or a change output vary, and it means a rule must list every fact it relies on.

## Source code

Everything is open source on GitHub: the node at [Modulus-zkFOL/modulus-node](https://github.com/Modulus-zkFOL/modulus-node), the zkFOL Plus compiler at [Modulus-zkFOL/zkFOL-Plus](https://github.com/Modulus-zkFOL/zkFOL-Plus), and the proving backend the verifier uses at [Modulus-zkFOL/zinc-plus](https://github.com/Modulus-zkFOL/zinc-plus).
