---
description: A proof-of-work chain where a spend is authorised by a succinct proof of a logic predicate.
---

# What Modulus is

Modulus is a layer-one chain whose spending conditions are first-order logic predicates. A box of coins commits to a predicate. To spend the box, a transaction presents a succinct proof that the predicate holds, and every node verifies that proof.

## One component replaced

Modulus is a fork of the Ergo reference client. The fork changes how a node decides whether an input may be spent. An Ergo node evaluates a script (an ErgoTree), and a Modulus node checks a proof that a committed predicate holds. The rest comes from Ergo unchanged:

* Autolykos v2 proof of work
* the peer-to-peer layer
* the authenticated UTXO state (AVL+ tree)
* the box model, with registers, tokens and data inputs
* storage rent
* the block structure and the emission schedule
* the wallet and the REST API

[Modulus and Ergo](modulus-and-ergo.md) lists what differs in more detail.

## Predicates and proofs

A predicate is authored with zkFOL Plus, a compiler and proof system for first-order logic predicates that builds on zkFOL. The testnet's proofs are made with Zinc+, the default prover of zkFOL Plus. Zinc+ is a succinct non-interactive argument (a SNARK). Given a predicate and a witness, zkFOL Plus produces two things:

* a **statement**, which is the canonical encoding of the claim, including its public values
* a **proof** that the statement is true

{% hint style="warning" %}
The proofs on this testnet are not zero-knowledge. Zinc+ does not hide the witness, and a proof can reveal part of it. Do not put a secret in a witness.
{% endhint %}

A box is locked by the SHA-256 hash of a statement. A spend supplies the statement and the proof. The node checks that the statement hashes to the value the box committed to, and asks the verifier whether the proof establishes the statement.

## The verifier

Proofs are checked by a native library, `libzkfol_zinc_plus.so`, which the node loads at startup. The library reports an identifier, and the network's configuration names the identifier every node must run:

```
zkfol-native:zkfol-statement-v2/zinc-plus-ad21f9e
```

A node whose library reports a different identifier logs the mismatch at startup and refuses every predicate spend. It refuses because two nodes that disagree about a proof would split the chain.

Consensus depends on the verifier having four properties:

| Property | Meaning |
| --- | --- |
| Total | It returns an answer for every input, including malformed proofs. |
| Deterministic | The same statement and proof give the same answer on every node. |
| Pure | It has no side effects, so answers can be cached and checks repeated. |
| No timeouts | A verdict never depends on how long the check took. |

Across the predicates measured so far, verifying one spend took between 3 and 8 milliseconds on the machine described in [Status and limits](status-and-limits.md#how-the-figures-were-measured).

## What a box can be locked by

From the first block of the testnet, a box is locked in one of four ways:

| Locked by | Spent with |
| --- | --- |
| A predicate | The statement and a proof of it. See [Predicate boxes](../using/predicate-boxes.md). |
| A contract | A proof about facts of the spending transaction, which the node computes itself. See [Box contracts](../using/box-contracts.md). |
| A key | A signature, as in an ordinary payment. The wallet uses this. |
| The protocol | A small set of propositions the protocol spends itself, such as mining rewards. |
