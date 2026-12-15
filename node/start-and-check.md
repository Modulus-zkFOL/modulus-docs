---
description: Start a node and confirm it is on the right chain with the right verifier.
---

# Start and check

## Start

```sh
java -Xmx2G \
  -Dzkfol.library=/opt/modulus/libzkfol_zinc_plus.so \
  -jar modulus-node-0.2.0-testnet.2.jar \
  --testnet --config /etc/modulus/node.conf
```

`-Dzkfol.library` is the path to the verifier library. `--testnet` selects the network. `--config` is the file from [Configure](configure.md).

## Three lines to look for

Before you trust a node, find these three lines in its output:

```
Modulus predicate verifier registered from the zkFOL library,
  as zkfol-native:zkfol-statement-v2/zinc-plus-ad21f9e.
Modulus predicate verifier zkfol-native:zkfol-statement-v2/zinc-plus-ad21f9e
  matches chainSettings.predicateVerifierId.
Genesis UTXO state generated with hex digest
  396c9b7fadbc4e2f96ab3a86bdef133f82617bca22481e3231d4d8f40e53d8b402
```

Each is a single line in the log, wrapped here to fit the page. The first says the verifier library was loaded and which one it is. The second says it is the verifier this network requires. The third appears the first time a node starts on an empty data directory, and says the node built the network's genesis state.

If any of them is missing or different, stop the node and see [Troubleshooting](troubleshooting.md). A node with the wrong verifier or the wrong genesis can appear to work until it reaches a block it cannot accept.

## Check the node's view

```sh
curl -s http://127.0.0.1:9052/info
```

The response from a node running release `0.2.0-testnet.2` includes these fields. The heights and the peer count shown here are examples.

```json
{
  "name": "modulus-testnet-6.0.5",
  "appVersion": "0.2.0-testnet.2",
  "network": "testnet",
  "fullHeight": 892,
  "headersHeight": 892,
  "peersCount": 4,
  "isMining": false,
  "genesisBlockId": "..."
}
```

| Field | What to check |
| --- | --- |
| `appVersion` | The release you meant to run. The `6.0.5` in `name` is the version of the Ergo protocol code and does not change with Modulus releases. |
| `peersCount` | Above zero. A node with no peers stays at height 0. |
| `fullHeight` | Rising, and close to what other operators report. |
| `genesisBlockId` | The same value every other operator reports. It is the id of the chain's first block. |

`genesisBlockId` is the reliable way to tell that two nodes are on the same chain. The genesis digest in the log is the same before any block exists, so it cannot tell two chains of the same network apart.

## Stop

Stop the node with an ordinary termination signal (`kill <pid>`, or Ctrl-C in a terminal). The node closes its databases before it exits. After a restart the wallet is locked again. See [Mining](mining.md) if the node mines.
