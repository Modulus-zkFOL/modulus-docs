---
description: Symptoms a node operator is likely to see, what they mean, and what to do.
---

# Troubleshooting

## At startup

| What the log says | What it means | What to do |
| --- | --- | --- |
| `No zkFOL library ...` | `-Dzkfol.library` is not set, the file is missing, or the system cannot load it. The node refuses every predicate spend. | Fix the path. Check the [requirements](requirements.md): Linux on x86_64 with glibc 2.34 or newer. |
| `predicateVerifierId is <id> but this node registered <other>` | The library is not the verifier this network requires. The node refuses every predicate spend and stops at the first block that contains one. | Use the library of the current release. Do not edit the configuration to match your library. |
| `Modulus STUB verifier registered ...` | The node found a test file instead of the library. It does not verify real proofs. | Set `-Dzkfol.library` to the real library. |
| A genesis digest other than `396c9b7f...b402` | The node is not using this network's settings. | Add `--testnet` to the command line. |
| `predicateVerifierId is unset` and another genesis digest, with `--testnet` given | Another node on the same machine was started in the same instant, and this one read an empty network configuration. | Stop this node, delete its data directory, and start it again on its own. |

## While running

| Symptom | What it means | What to do |
| --- | --- | --- |
| Height stays at 0 and `peersCount` is 0 | The node has no peers to synchronise with. | See [Peers](peers.md). |
| Peers connect and are dropped at once | The peer is on another network or chain, or one of you started without `--testnet`. | Compare releases, flags and `genesisBlockId` with the other operator. |
| `genesisBlockId` differs from other operators' | The node is on a chain of its own. | Stop it, delete the data directory, make sure `offlineGeneration` is not set, and start again with a peer of the network. |
| `Miner can't load secret key from wallet: Wallet is locked` | The wallet is locked, as it is after every restart. | [Unlock it](mining.md#unlock-after-every-restart). |
| `Invalid solution for current candidate and no previous candidate available`, logged at `ERROR` by the miner | The miner found a solution for a block just after another miner's block replaced it. | No action is needed. |
| `has not delivered network object 3 : <id> on time`, repeating every 10 seconds | The node runs release `0.2.0-testnet.1`, which keeps asking for a proof sent beside its transaction. | [Upgrade](upgrade.md) to `0.2.0-testnet.2`. Until then, a restart stops the repeats for the proofs seen so far. |
| The node stops following the chain at one block and logs that the block is invalid | Usually the wrong verifier library. | Check the first two of the [three lines](start-and-check.md). |

## Transactions

| Symptom | What it means |
| --- | --- |
| A spend is refused with `Scripts of all transaction inputs should pass verification` | The node did not accept the proof for one of the inputs. The proof may be invalid, made for a different statement or, for a contract, made for a different transaction. |
| `POST /transactions` refuses a version 2 or version 5 spend | Those spends carry their proof beside the transaction. Send them to `POST /transactions/withProofs`. See [Predicate boxes](../using/predicate-boxes.md). |
