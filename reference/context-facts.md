---
description: Every fact about a spending transaction that a contract's rule can read.
---

# Context facts

A contract's context descriptor is a list of entries. Each entry names one fact about the spending transaction, and the node writes that fact into the corresponding public value of the rule. See [Box contracts](../using/box-contracts.md) for how they are used.

## Which box

Facts about a box say which box they mean:

| Reference | Meaning |
| --- | --- |
| `SELF` | The box being spent |
| `IN i` | Input number `i` of the transaction |
| `OUT i` | Output number `i` |
| `DATA i` | Data input number `i` |

## The facts

| Fact | Value |
| --- | --- |
| `ONE` | The constant 1 |
| `CONST(n)` | A non-negative constant, used for a public parameter of the rule |
| `COUNT` | The number of inputs, outputs or data inputs |
| `SELFINDEX` | The position of the spent box among the inputs |
| `VALUE(box)` | The amount in the box, in nanoERG |
| `CREATION(box)` | The box's creation height |
| `SCRIPT(box, word)` | One word of the Blake2b-256 hash of the box's proposition |
| `BOXID(box, word)` | One word of the box's id. Not available for outputs. |
| `REGLEN(box, register)` | The number of elements in a register that holds a list of integers |
| `REGLONG(box, register, index)` | One element of such a register |
| `REGWORD(box, register, word)` | One word of a register that holds exactly 32 bytes |
| `TOKENS(box)` | The number of token entries in the box |
| `TOKENID(box, slot, word)` | One word of the id of the token in a slot |
| `TOKENAMT(box, slot)` | The amount of the token in a slot |
| `SIGNED(key)` | 1 if the named key signed the spending transaction, otherwise 0 |
| `SIGNEDBY(box, register)` | The same, for the key named in a register of a box |

Registers are R4 to R9. A 32-byte value, such as a hash or an id, is read as eight words, numbered 0 to 7.

## Rules the facts follow

| Rule | Detail |
| --- | --- |
| Every fact has a value | A box that does not exist, a register that is absent or holds another type, and an element or slot out of range all read as 0. A rule that must distinguish 0 from absent also reads `COUNT`, `TOKENS` or `REGLEN`. |
| Types are strict | A register is read only as the type the fact names. A single integer is not read as a list of one. |
| One encoding | A descriptor with an unknown fact, a field out of range or a trailing byte is invalid, and the node refuses the spend that carried it. |
| No fact depends on the block | Every fact is determined by the transaction and the boxes it spends or reads. |

A descriptor holds between 1 and 255 entries.
