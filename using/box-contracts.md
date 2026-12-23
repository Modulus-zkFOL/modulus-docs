---
description: Boxes locked by a rule about the transaction that spends them.
---

# Box contracts

A [predicate box](predicate-boxes.md) can be spent by anyone who proves its statement, in any transaction. A contract box is locked by a **rule** about the transaction that spends it, so the rule can say where the coins go, when they can move and who has to sign.

## How it works

A contract box commits to two things:

* a **rule**, which is a zkFOL predicate with its public values left open
* a **context descriptor**, which is a list saying which fact about the spending transaction fills each public value

When a transaction spends the box, the node reads those facts from the transaction itself, writes them into the rule's public values, and asks the verifier whether the proof establishes the resulting statement.

The spender does not supply the public values. The node computes them from the transaction and builds the statement itself, so a proof cannot claim facts that differ from the transaction.

This has three consequences:

1. A proof made for one transaction is refused in any other, because another transaction produces different facts.
2. A rule that constrains a fact, such as "output 0 pays this address", cannot be proved by a transaction that breaks it.
3. The verifier is the same one that checks predicate spends. The only difference is that the node assembles the statement.

## What a rule can read

A fact is a value determined by the spending transaction and the boxes it spends or reads. [Context facts](../reference/context-facts.md) lists them all. In summary:

| A rule can read | For example |
| --- | --- |
| Values | How many coins a given input or output holds |
| Scripts | Whether an output pays a given address |
| Heights | An output's creation height |
| Registers | Numbers or a 32-byte value stored in a box |
| Tokens | Which tokens a box holds, and how many |
| Counts and positions | How many outputs there are, and where the spent box sits among the inputs |
| Identity | The id of the box being spent |
| Signatures | Whether a given key signed the transaction |

No fact depends on which block includes the transaction, so a transaction that is valid stays valid while it waits to be mined.

## Time

Consensus already requires an output's creation height to be no later than the block that includes it. A rule that must not be satisfied before height T therefore reads the creation height of an output and requires it to be at least T. The spender sets it to the current height, and the transaction stays valid in every later block.

There is no fact yet for requiring that a spend happens before a given height. A design that seems to need one can usually be restated. The escrow example does this by allowing a refund after the timeout and a release at any time with a signature.

## State

A contract keeps state in the registers of its box. A rule can require that an output recreates the box under the same contract with its registers updated, and read both the old and the new values as facts. The vesting example carries its next payment height this way.

## Signatures

A descriptor entry can ask whether a particular key signed the spending transaction. The answer, 1 or 0, becomes a public value like any other, and the rule decides how to use it. A rule can require a signature always, require it on one branch only, or count signatures so that any two of three are enough.

A key is named by 32 bytes, the Blake2b-256 hash of its pay-to-public-key proposition. The name can be fixed in the descriptor or read from a register, which lets one contract serve many boxes with different parties. The signature is the same kind a wallet makes for an ordinary payment, and it covers the whole transaction.

## How the proof travels

| Version | Proof travels |
| --- | --- |
| 4 | In the input, DEFLATE compressed, as for predicate version 3 |
| 5 | In the block's proofs section, named by digest, as for predicate version 2 |

Submit a version 4 spend to `POST /transactions` and a version 5 spend to `POST /transactions/withProofs`.

## Limits

* The node has one value for each fact, so a rule cannot iterate. A rule that sums over an unknown number of outputs cannot be written yet.
* A proof that is bound to a transaction does not establish who owns the box. Anyone who knows a witness can make a new proof for a transaction of their own, and a witness cannot be relied on to stay secret, because the proofs are not zero-knowledge. To control who can spend a box, write a rule that constrains the transaction or requires a signature.
* A proof is bound only to the facts the descriptor lists. Two transactions that agree on every listed fact can use the same proof. This lets a fee or a change output vary, and it means a rule must list every fact it relies on.
* Constants of a rule are part of what the box commits to, so changing a constant changes the address. Parameters that should vary between boxes of one contract belong in registers.

## Writing a contract

Contracts are written with the zkFOL Plus compiler, which checks the limits above and produces the rule, the descriptor and, for each spend, the proof. The compiler is at [Modulus-zkFOL/zkFOL-Plus](https://github.com/Modulus-zkFOL/zkFOL-Plus). [Contract examples](contract-examples.md) describes four contracts that have been run end to end.
