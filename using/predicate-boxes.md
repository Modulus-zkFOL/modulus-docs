---
description: Locking coins with a predicate, and spending them with a proof.
---

# Predicate boxes

A predicate box is locked by the hash of a statement, and anyone who can prove the statement can spend the box. [Boxes, predicates and proofs](../overview/boxes-predicates-and-proofs.md) explains the model. This page describes the steps of one spend.

{% hint style="info" %}
Statements and proofs are produced with zkFOL Plus, the compiler at [Modulus-zkFOL/zkFOL-Plus](https://github.com/Modulus-zkFOL/zkFOL-Plus). The steps below describe what each tool does.
{% endhint %}

## 1. Produce the statement and the proof

From a predicate and a witness, zkFOL Plus produces the three values a spend needs:

```elixir
{:ok, spend} = Zkfol.Spend.build(pred, witness, claims: [{"n", 1, 2}], len: 2)
Zkfol.Spend.hex(spend)   # => %{commitment: ..., statement: ..., proof: ...}
```

* the **commitment** is the SHA-256 hash of the statement's canonical encoding
* the **statement** is what the proof establishes, including the public values named in `claims`
* the **proof** is what the node verifies

The proof is not zero-knowledge and can reveal part of the witness, so do not put a secret in a witness.

A value binds the box only if it is named as a claim. Otherwise two different witnesses of the same predicate can produce the same statement, and either one opens a box locked by it.

Use the version of zkFOL Plus that the network's verifier was built from. `MANIFEST.txt` in the [release](../reference/releases.md) gives its Git commit. A statement made by zkFOL 0.5.0, the compiler of the testnet's first chain, is not accepted. Later versions of zkFOL Plus write the statement of many predicates differently, among them every predicate with a comparison such as `>`, and a different statement has a different commitment. Lock and open a box with the same version.

## 2. Make the address

The address encodes the commitment, the network prefix (48) and the proposition version, which decides how the proof will travel:

| Version | Proof travels | Submit the spend to |
| --- | --- | --- |
| 3 | In the input, DEFLATE compressed | `POST /transactions` |
| 1 | In the input, raw. Only for a proof under 65,535 bytes. | `POST /transactions` |
| 2 | Beside the transaction, named in the input by digest | `POST /transactions/withProofs` |

Version 3 is the usual choice. Use version 2 when the proof does not fit in an input even after compression.

## 3. Fund the box

Pay the address like any other, for example with the [wallet](wallet-and-addresses.md). The payment creates a box locked by your statement.

## 4. Spend it

Build a transaction that spends the box. Its input carries the statement and, for versions 1 and 3, the proof. Submit it:

```sh
# versions 1 and 3
curl -s -X POST http://127.0.0.1:9052/transactions \
  -H "Content-Type: application/json" -d @transaction.json

# version 2: the transaction and its proofs together
curl -s -X POST http://127.0.0.1:9052/transactions/withProofs \
  -H "Content-Type: application/json" -d @body.json
```

The body for `withProofs` has two fields:

```json
{
  "transaction": { "...": "the transaction, as for POST /transactions" },
  "proofs": ["<proof as hex>"]
}
```

`POST /transactions` cannot accept a version 2 spend, because the input only names the proof and that route has no way to receive the proof itself.

## The node's response

A spend the node accepts returns the transaction id, and the transaction is mined like any other. A version 2 spend's proof is then carried in the block's proofs section.

A spend the node refuses returns HTTP 400 with `Scripts of all transaction inputs should pass verification`. In rehearsal, a tampered proof and an empty proof were each refused this way against a box that the genuine proof then spent, for all three versions.

## Costs and limits

* The proof field of an input holds at most 65,535 bytes.
* Cost is charged on the statement's size and on the proof's uncompressed size.
* A spend whose statement and proof could not fit within a block's cost limit is refused before the verifier is consulted.
