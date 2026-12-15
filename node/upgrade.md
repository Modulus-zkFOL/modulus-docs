---
description: Moving a node to a new release, and what to do when the chain restarts.
---

# Upgrade

## A new release on the same chain

A release that does not change the chain's rules is a drop-in replacement:

1. Stop the node.
2. Replace the jar. Replace the verifier library only if the release notes say it changed.
3. Start the node on the same data directory, with the same configuration.
4. Check `appVersion` in `/info`, and the first two of the [three lines](start-and-check.md).
5. If the node mines, unlock its wallet.

Release `0.2.0-testnet.2` is of this kind. It changes how a node mines, when it announces a block and how it requests a proof. The rules for a valid block are unchanged. In testing, nodes with its mining and announcement changes shared one chain with nodes of `0.2.0-testnet.1`. Its verifier library is the same file as the first release's.

## A new chain

The testnet can be restarted from genesis. When that is announced:

1. Stop the node.
2. Take the release the announcement names, jar and library.
3. Start from an **empty data directory**. Delete the old one or point `ergo.directory` somewhere new. A node does not check again what it has already stored, so a node started on an old chain's directory carries on from that chain's tip.
4. Check all three of the [three lines](start-and-check.md), and compare `genesisBlockId` with the announced value.

A wallet in the old data directory records boxes of the old chain, which do not exist on the new one. Create a wallet on the new chain as in [Mining](mining.md).
