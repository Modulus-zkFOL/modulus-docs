---
description: How a node finds the network while there are no seed nodes.
---

# Peers

The testnet has no seed nodes yet. Operators exchange addresses and name each other in their configuration:

```hocon
scorex.network {
  declaredAddress = "203.0.113.10:9023"
  knownPeers = ["198.51.100.7:9023", "198.51.100.8:9023"]
}
```

`knownPeers` needs at least one node that is already on the chain. Once connected, nodes tell each other about further peers. `declaredAddress` is how you are announced to them, so set it to an address the others can reach, and open TCP port 9023 to them.

## A node with no peers

A node with no peers stays at height 0 until it connects to one. Check `peersCount` in `/info`, confirm that the peers in `knownPeers` run the same release and chain, and confirm that port 9023 is reachable in both directions.

## Peers that are refused

A node drops a peer at the handshake when the peer's network magic differs. That happens with a node of another network, with a node of the testnet's first chain, and with a node that was started without `--testnet`. This does not indicate a fault in your node.

## How the chain was started

One node started the chain, using a setting that lets a node mine with no peers connected. Every other node joins that chain through its peers. Two nodes that each start a chain do not merge afterwards, even when they are connected to each other. In a test, two such nodes stayed on their own chains and neither logged an error.

To confirm you are on the network's chain, compare `genesisBlockId` in `/info` with the value the other operators report. If it differs, stop the node, delete its data directory, check that `offlineGeneration` is not set, and start it again with a peer of the network in `knownPeers`.
