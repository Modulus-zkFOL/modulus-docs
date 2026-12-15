---
description: Four contracts that have been run end to end, and what each one enforces.
---

# Contract examples

Each contract below has been run end to end. In each run the boxes were funded, every spend the rule allows was accepted and mined, and every spend it forbids was refused. The table gives the number of individual checks in each run, all of which gave the expected result.

| Contract | Run on | Checks |
| --- | --- | --- |
| Signed box | Testnet configuration | 27 |
| Ownership | Testnet configuration | 29 |
| Escrow | Testnet configuration | 76 |
| Vesting | Local development network, same verifier | 81 |

## Signed box

This is the smallest contract that uses a signature. The box can be spent only in a transaction signed by one key.

The run refused an unsigned spend, a spend signed by another key, a spend carrying the right key's signature for a different transaction, and a signed spend that paid one nanoERG too little.

Its rule is 321 bytes and its proof 1,268 bytes.

## Ownership

This run uses ordinary boxes that belong to a key together with a contract. A vesting box pays its beneficiary, and the transaction's fee comes from a box under a key, which signs. The beneficiary then spends what the contract paid.

The run refused the same transaction when it was unsigned and when it was signed by a different key.

## Vesting

A box holds coins for a beneficiary and releases them in instalments. Its state is `next`, the earliest height of the next payment, kept in a register. A spend must not happen before `next`. It is valid in one of two ways, depending on how much the box holds:

| Branch | When | What the transaction must do |
| --- | --- | --- |
| Continue | While enough would remain after the payment | Pay exactly one instalment to the beneficiary and put the remainder back under the same contract, with `next` advanced by one period |
| Close | When less than one instalment plus a small floor remains | Pay everything to the beneficiary |

No signature is required. Anyone may build the transaction, because the coins can only go to the beneficiary or back into the box.

## Escrow

A box holds coins that a buyer has set aside for a seller. Its registers hold the terms:

| Register | Holds |
| --- | --- |
| R4 | The buyer's key |
| R5 | The seller's key |
| R6 | The arbiter's key |
| R7 | The timeout, as a height |

A spend pays the box's whole value through output 0. It is valid in one of three ways:

| Branch | Pays | Signed by |
| --- | --- | --- |
| Release | The seller | The buyer or the arbiter |
| Refund | The buyer | The seller or the arbiter |
| Take back | The buyer | The buyer, in a transaction dated at the timeout or later |

A signature only selects which of the two parties is paid. No combination of signers, including all three together, can send the coins to a third key or pay less than the whole value. The arbiter can decide between the buyer and the seller but cannot take the coins. If the seller never responds, the buyer can take the coins back after the timeout.

The three parties are named in the box's registers, so every escrow made with this contract has the same address. Two escrows differ only in their register values.
