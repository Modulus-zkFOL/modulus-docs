---
description: The configuration file of a testnet node, and the settings that matter.
---

# Configure

Everything that defines the network is built into the jar and selected with the `--testnet` flag. Your configuration file holds only local settings, such as the data directory, the addresses to bind, your peers and whether the node mines.

## A configuration file

```hocon
ergo {
  directory = "/var/lib/modulus/.ergo"
  networkType = "testnet"
  node {
    mining = false
  }
}

scorex {
  network {
    bindAddress = "0.0.0.0:9023"
    declaredAddress = "203.0.113.10:9023"
    knownPeers = ["198.51.100.7:9023", "198.51.100.8:9023"]
  }
  restApi {
    bindAddress = "127.0.0.1:9052"
    apiKeyHash = "<hex of the Blake2b-256 hash of your API key>"
  }
}
```

| Setting | Meaning |
| --- | --- |
| `ergo.directory` | Where the node keeps the chain, the state and the wallet. Start with an empty directory. |
| `ergo.node.mining` | Whether this node mines. See [Mining](mining.md). |
| `scorex.network.bindAddress` | The address and port the node listens on for peers. |
| `scorex.network.declaredAddress` | The address other nodes should use to reach you. Set it to your public address. |
| `scorex.network.knownPeers` | The peers to connect to first. See [Peers](peers.md). |
| `scorex.restApi.bindAddress` | The address and port of the REST API. |
| `scorex.restApi.apiKeyHash` | The hash of the key that protects the API's private routes. |

{% hint style="warning" %}
The network is selected by the `--testnet` flag on the command line. Setting `networkType = "testnet"` in the file does not select it. A node started without the flag builds a different genesis and cannot follow the testnet.
{% endhint %}

## Set your own API key

The wallet routes, among others, require an API key. The node stores only the hash of the key. Choose a key, compute its Blake2b-256 hash, and put the hash in `apiKeyHash`:

```sh
python3 -c "import hashlib, sys; print(hashlib.blake2b(sys.argv[1].encode(), digest_size=32).hexdigest())" '<your key>'
```

Send the key itself in the `api_key` header of each request that needs it. Do not use a key you have seen in an example or a sample configuration.

## Keep the API private

Bind the REST API to `127.0.0.1` unless you have a reason not to, as in the example above. A configuration that leaves `restApi.bindAddress` out binds the API to every network interface. The API can move the wallet's coins, so reach it through a tunnel or a reverse proxy you control if you need it from elsewhere.

## Settings to leave alone

* `ergo.node.offlineGeneration` lets a node mine with no peers. Only the node that starts a new chain needs it. Leave it at its default, `false`. A second node that sets it starts a chain of its own.
* Leave `ergo.node.internalMinersCount` at 1. Additional miner threads search the same nonces, so they add no hash rate.
