---
description: The values that define the Modulus testnet's current chain.
---

# Network parameters

These are the parameters of the testnet's current chain, which is its second. They are built into the node's jar and selected with the `--testnet` flag, so operators do not set them.

## Identity

| Parameter | Value |
| --- | --- |
| Network magic | `MOT2` (bytes 77, 79, 84, 50) |
| Address prefix | 48 |
| Genesis state digest | `396c9b7fadbc4e2f96ab3a86bdef133f82617bca22481e3231d4d8f40e53d8b402` |
| Verifier identifier | `zkfol-native:zkfol-statement-v2/zinc-plus-ad21f9e` |
| Peer-to-peer port | 9023 |
| REST API port | 9052 |
| Node name | `modulus-testnet-6.0.5` |

Address prefix 64 is reserved for a Modulus mainnet and is not in use.

## Blocks and mining

| Parameter | Value |
| --- | --- |
| Proof of work | Autolykos v2 |
| Target block interval | 10 seconds |
| Difficulty adjustment | Every 128 blocks |
| Initial difficulty | 1 |
| Block reward | 75 coins for the first 525,600 blocks, then 3 fewer every 64,800 blocks |
| Reward maturity | 720 blocks |
| Founders' reward | None |

## Spending conditions

| Parameter | Value | Meaning |
| --- | --- | --- |
| Predicates only, from height | 1 | From the first block, a box is locked by a predicate, a contract, a key or a protocol proposition. General ErgoScript is not accepted. |
| Contracts from height | 1 | Contract boxes, boxes under a key, and signatures are valid from the first block. |
| Proof field of an input | 65,535 bytes | Larger proofs travel compressed or in the block's proofs section. |

## The first chain

The testnet's first chain used network magic `MODT` and an earlier verifier, and it is no longer in use. A node of the current chain drops a first-chain peer at the handshake. The genesis state digest is the same on both chains, so the two are distinguished by the network magic and the verifier identifier.
