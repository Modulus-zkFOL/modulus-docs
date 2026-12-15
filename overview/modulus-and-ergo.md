---
description: What Modulus keeps from the Ergo reference client and what it changes.
---

# Modulus and Ergo

Modulus is a fork of the Ergo reference client at version 6.0.5. The fork is kept small so that Ergo's fixes can still be merged and the difference can be reviewed. Measured against the Ergo code it started from, Modulus adds about twenty source files and changes about forty of Ergo's several hundred.

## The same as Ergo

* Autolykos v2 proof of work and the difficulty adjustment rule
* the peer-to-peer protocol and block synchronisation
* the box model, with values, tokens, registers and data inputs
* the authenticated state and its proofs
* storage rent
* the emission schedule of 75 coins a block for the first 525,600 blocks, then 3 fewer every 64,800 blocks
* the 720-block delay before a mining reward can be spent
* the wallet and the REST API, including the unit name nanoERG (1 coin is 1,000,000,000 nanoERG)

## Different from Ergo

| Area | Ergo | Modulus testnet |
| --- | --- | --- |
| Spending condition | An ErgoScript program | A zkFOL predicate or contract, a key, or a protocol proposition |
| Validator | The ErgoTree interpreter | A proof verifier, loaded as a native library |
| Block contents | Header, transactions, extension, state proofs | The same, plus a proofs section for proofs that travel outside transactions |
| Address prefix | 0 on mainnet, 16 on testnet | 48 |
| Network magic | Ergo's | `MOT2` |
| Block interval | 2 minutes on mainnet | 10 seconds |
| Founders' reward | Yes | None |
| Seed nodes | Ergo's | None yet. Operators name their peers. |

An address made on the Modulus testnet does not parse on Ergo's networks, and a Modulus node drops a peer with different magic bytes at the handshake, so the two networks cannot be mixed up.

## Ergo names in the code

Package paths, many type names and the unit names still say Ergo. Renaming them would make the fork much larger and Ergo's security fixes harder to merge. The node name, the agent name and the release files say Modulus.
