---
description: Addresses on the Modulus testnet and the wallet built into the node.
---

# Wallet and addresses

## Addresses

Modulus testnet addresses use network prefix 48. Ergo uses 0 for its mainnet and 16 for its testnet, so an address made here does not parse on either, and an Ergo address does not parse here.

There are three kinds of address:

| Kind | Pays to |
| --- | --- |
| A key address | A public key. The wallet's own addresses are of this kind. |
| A predicate address | A [predicate box](predicate-boxes.md). The address encodes the commitment to a statement and the version that says how its proof travels. |
| A contract address | A [contract box](box-contracts.md). The address encodes the commitment to a rule and its context descriptor. |

## Units

The API gives amounts in nanoERG, a name inherited from Ergo. One coin is 1,000,000,000 nanoERG.

## The node's wallet

Every node has a wallet, reached through the REST API with your API key. Create it with `POST /wallet/init` and unlock it after each restart with `POST /wallet/unlock`, as shown in [Mining](../node/mining.md).

List the wallet's addresses:

```sh
curl -s http://127.0.0.1:9052/wallet/addresses -H "api_key: <your key>"
```

Read its balance:

```sh
curl -s http://127.0.0.1:9052/wallet/balances -H "api_key: <your key>"
```

Send a payment of one coin:

```sh
curl -s -X POST http://127.0.0.1:9052/wallet/payment/send \
  -H "Content-Type: application/json" -H "api_key: <your key>" \
  -d '[{"address":"<address>","value":1000000000}]'
```

The response is the transaction's id. The wallet chooses the inputs, adds the fee and returns the change to itself. Until a block includes the transaction, it can be seen in the node's pool:

```sh
curl -s http://127.0.0.1:9052/transactions/unconfirmed/byTransactionId/<id>
```

## Where coins come from

There is no faucet. Coins enter circulation as mining rewards of 75 coins a block, and a reward can be spent 720 blocks after it was mined. To get testnet coins, mine them or ask an operator who mines.
