---
description: The node's REST API, and the routes that are specific to Modulus.
---

# REST API

The node serves Ergo's REST API on port 9052. Interactive documentation is built in:

| | |
| --- | --- |
| Swagger UI | `http://127.0.0.1:9052/swagger` |
| OpenAPI description | `http://127.0.0.1:9052/api-docs/openapi.yaml` |

Routes that read the wallet, spend from it, or change the node require the `api_key` header. See [Configure](../node/configure.md) for setting the key.

## Routes used on these pages

| Route | Purpose |
| --- | --- |
| `GET /info` | The node's version, heights, peer count and `genesisBlockId` |
| `GET /blocks/at/{height}` | The ids of the blocks the node holds at a height, best chain first |
| `GET /blocks/{id}` | A full block, including its proofs section if it has one |
| `POST /wallet/init` | Create the wallet. Returns the mnemonic once. |
| `POST /wallet/unlock` | Unlock the wallet after a restart |
| `GET /wallet/addresses` | The wallet's addresses |
| `GET /wallet/balances` | The wallet's balance |
| `POST /wallet/payment/send` | Send a payment from the wallet |
| `POST /transactions` | Submit a signed transaction |
| `POST /transactions/withProofs` | Submit a transaction together with proofs that travel beside it |
| `GET /transactions/unconfirmed/byTransactionId/{id}` | Look up a transaction waiting in the pool |

## What Modulus adds

`POST /transactions/withProofs` takes `{"transaction": ..., "proofs": ["<hex>", ...]}`. It is the only way to submit a spend whose input names its proof by digest, which applies to predicate version 2 and contract version 5.

`GET /blocks/{id}` returns the block's proofs section under `blockProofs` when the block carries proofs outside its transactions. The block header commits to that section.

The other routes behave as they do on Ergo. One difference from Ergo is that boxes locked by general ErgoScript are not accepted on this chain.
