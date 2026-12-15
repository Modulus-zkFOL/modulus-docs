---
description: Terms used on these pages.
---

# Glossary

**Box.** The unit of state. A box holds a value, optional tokens, registers and a proposition. Transactions spend boxes and create new ones.

**Proposition.** The part of a box that says how it may be spent. On Modulus it is a predicate, a contract, a key or a protocol proposition.

**Predicate.** A first-order logic condition. A predicate box can be spent by anyone who proves its statement.

**Statement.** The canonical encoding of what a proof establishes, which is a predicate together with its public values.

**Commitment.** The 32-byte hash a box is locked by. For a predicate box, the SHA-256 hash of the statement. For a contract box, a hash of the rule and the context descriptor.

**Proof.** A succinct proof that a statement is true, made with Zinc+ and verified by the node. It is not zero-knowledge and can reveal part of the witness.

**Witness.** The data a prover uses to produce a proof. The witness itself is not published, but a proof can reveal part of it.

**Verifier.** The native library the node loads to check proofs.

**Verifier identifier.** The string the verifier reports about itself. The network's configuration names the identifier every node must run.

**Proposition version.** A byte in the proposition that says what the commitment covers and how the proof travels. Versions 1 to 3 are predicate boxes. Versions 4 and 5 are contract boxes.

**Proofs section.** The part of a block that carries proofs which travel outside their transactions. The block header commits to it.

**Contract.** A box locked by a rule about the transaction that spends it.

**Rule.** The predicate of a contract, with its public values left open for the node to fill in.

**Context descriptor.** The list that says which fact about the spending transaction fills each public value of a rule.

**Fact.** A value determined by the spending transaction and the boxes it spends or reads, such as an output's amount or whether a key signed.

**Key id.** The 32 bytes that name a key in a contract. It is the Blake2b-256 hash of the key's pay-to-public-key proposition.

**nanoERG.** The unit the API uses for amounts, inherited from Ergo. One coin is 1,000,000,000 nanoERG.

**Reward maturity.** The number of blocks, 720, that must pass before a mining reward can be spent.

**Network magic.** Four bytes at the start of every peer-to-peer message. Nodes with different magic cannot connect.

**Genesis block id.** The id of a chain's first block, reported by `/info`. Two nodes on the same chain report the same value.
