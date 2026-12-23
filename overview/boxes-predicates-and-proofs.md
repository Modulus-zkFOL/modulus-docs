---
description: How a predicate box is locked, what a spend carries, and what the node checks.
---

# Boxes, predicates and proofs

## The box model

Modulus uses Ergo's box model. A box holds a value, optional tokens, registers for data, and a proposition that says how the box may be spent. A transaction spends existing boxes and creates new ones, and the set of unspent boxes is the chain's entire state.

## A predicate box

The proposition of a predicate box is 36 bytes long. It consists of three fixed bytes that mark it as a Modulus proposition, a version byte and a 32-byte commitment. The commitment is the SHA-256 hash of the canonical statement encoding, which covers both the predicate and its public values.

To spend the box, the transaction input carries the statement and a proof. The node:

1. checks that the statement hashes to the box's commitment
2. asks the verifier whether the proof establishes the statement
3. charges the spend a cost that grows with the size of the statement and the proof

If either check fails, the transaction is refused. In rehearsal, a spend with a tampered proof and a spend with an empty proof were both refused against a box that the genuine proof then spent.

{% hint style="info" %}
Anyone who can produce a proof of the statement can spend a predicate box, in any transaction. To control who can spend the coins or where they go, use a [box contract](../using/box-contracts.md).
{% endhint %}

## Three ways to carry the proof

An input's proof field holds at most 65,535 bytes, and proofs can be larger than that. The version byte of the proposition says how the proof travels.

| Version | The proof travels | Use it when |
| --- | --- | --- |
| 1 | In the input, as raw bytes | The proof has been measured and fits the field. |
| 3 | In the input, compressed with DEFLATE | The usual choice for a proof that fits once compressed. |
| 2 | Outside the transaction. The input names the proof by its 32-byte digest. | The proof does not fit, or you do not want to depend on compression. |

A version 2 proof travels beside its transaction into the mempool and then in a dedicated section of the block, the **proofs section**. The block header commits to that section, and nodes download and store it like any other part of the block. A node that joins later fetches it with the rest of the chain.

The cost of a spend is charged on the uncompressed length of its proof, so compressing a proof does not reduce that cost.

## Sizes we have measured

| Proof | Raw | Compressed |
| --- | --- | --- |
| The `hop(64)` example predicate | 46,506 bytes | 12,895 bytes |
| A vesting contract spend | 96,417 bytes | 20,925 bytes. The raw proof does not fit the field, so it is carried compressed or in the proofs section. |
| The smallest signed contract | 1,264 bytes | 395 bytes |

The two contract sizes were measured with the compiler rather than in a rehearsal, and do not depend on the machine. Proof size depends on the shape of the predicate, and compression ratios vary widely with it. Measure a proof before choosing version 1.

## Contracts

Versions 4 and 5 lock a box by a contract instead of a fixed statement. The proof is then about facts of the spending transaction, which the node computes itself. Version 4 carries the proof like version 3, and version 5 like version 2. [Box contracts](../using/box-contracts.md) describes them.
