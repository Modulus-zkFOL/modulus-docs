---
description: Documentation for running a node on the Modulus testnet and building on it.
---

# Modulus testnet

Modulus is a proof-of-work layer-one chain in which coins are locked by first-order logic predicates. To spend them, a transaction carries a succinct proof that the predicate holds. Nodes verify that proof, where an Ergo node would run a script.

Modulus is a fork of the [Ergo](https://ergoplatform.org/) reference client. It keeps Ergo's proof of work, peer-to-peer layer, authenticated state and block structure. The one component it replaces is the validator that decides whether an input may be spent.

{% hint style="warning" %}
This is a testnet. Its coins have no value, the software has not been audited (an external audit is in progress), and the chain can be restarted from genesis. Do not use it to hold anything you need to keep.
{% endhint %}

## Where to start

| If you want to | Read |
| --- | --- |
| Understand what Modulus changes and why | [What Modulus is](overview/what-is-modulus.md), then [Boxes, predicates and proofs](overview/boxes-predicates-and-proofs.md) |
| Run a node | [Requirements](node/requirements.md), then the pages under Run a node in order |
| Mine | [Mining](node/mining.md) |
| Lock coins with a predicate or a contract | [Predicate boxes](using/predicate-boxes.md) and [Box contracts](using/box-contracts.md) |
| Look up a value | [Network parameters](reference/network-parameters.md) and [Releases](reference/releases.md) |
| See the provers zkFOL Plus offers and the research behind them | [Faster provers and privacy](research/faster-provers-and-privacy.md) |

## What these pages cover

The procedures on these pages are the ones the testnet has been rehearsed with. Where a page gives a number, it was measured on the testnet's own configuration, except on the research pages, which describe their own measurements. [Status and limits](overview/status-and-limits.md) lists what has not been tested yet. In particular, every rehearsal so far ran on a single machine.
