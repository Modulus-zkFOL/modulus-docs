---
description: Mining on the testnet with the node's built-in miner.
---

# Mining

The node has a built-in CPU miner, which is all the testnet needs. In the release rehearsal each of three mining nodes tried about 1,250 nonces a second, on the machine described in [Status and limits](../overview/status-and-limits.md#how-the-figures-were-measured).

## Turn it on

```hocon
ergo.node {
  mining = true
  useExternalMiner = false
}
```

`useExternalMiner = false` selects the built-in miner. Leave `internalMinersCount` at 1. Every thread of a node searches the same nonces, so more threads add no hash rate.

The node also has Ergo's interface for external mining software. It has not been tested on the testnet.

## Create the wallet

The miner signs with a key from the node's wallet, so the wallet must exist and be unlocked. Create it once:

```sh
curl -s -X POST http://127.0.0.1:9052/wallet/init \
  -H "Content-Type: application/json" -H "api_key: <your key>" \
  -d '{"pass":"<a wallet password>","mnemonicPass":""}'
```

The response contains the wallet's mnemonic, which is shown only once. Store it somewhere safe and keep it out of logs and shell history.

## Unlock after every restart

After a restart the wallet is locked, and a mining node does not mine until it is unlocked. Its log repeats this line every four seconds until then:

```
Miner can't load secret key from wallet: Wallet is locked
```

Unlock it:

```sh
curl -s -X POST http://127.0.0.1:9052/wallet/unlock \
  -H "Content-Type: application/json" -H "api_key: <your key>" \
  -d '{"pass":"<the wallet password>"}'
```

## Rewards

A block pays its miner 75 coins. A reward can be spent 720 blocks after the block that paid it, which is about two hours at the target block interval of 10 seconds. `GET /wallet/balances` shows what the wallet holds.

## What to expect

Blocks arrive every 10 seconds on average, and the difficulty adjusts every 128 blocks.

In the rehearsal of release `0.2.0-testnet.2`, three nodes mining against each other on one machine produced no competing block in 238 heights and no reorganisation. A block reached the other nodes in a median of 0.06 seconds, and in 0.74 seconds at the longest.

Occasionally a miner finds a solution for a block just after another miner's block has replaced it. The node refuses the solution, and the mining thread logs the refusal at `ERROR`:

```
Accepting solution or preparing candidate did not succeed
... Invalid solution for current candidate and no previous candidate available
```

This is expected when two miners find a block at nearly the same time, and it needs no action.

{% hint style="info" %}
Release `0.2.0-testnet.1` has faults that appear when more than one node mines. Its miner repeats solutions, its log fills with `None.get`, and blocks reach other nodes late, which produces many competing blocks. Upgrade before mining alongside others. See [Upgrade](upgrade.md).
{% endhint %}
