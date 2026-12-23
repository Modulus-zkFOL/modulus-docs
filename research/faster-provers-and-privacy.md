---
description: What two studies found about running zkFOL on faster provers with privacy, what zkFOL Plus now offers, and what it means for the testnet.
---

# Faster provers and privacy

Every proof on the Modulus testnet is made with Zinc+. In December 2026 two studies asked whether zkFOL could run on faster, actively maintained proof systems, ideally with privacy. Labels such as [E, env Q] are explained [at the end](#how-the-figures-were-measured).

{% hint style="info" %}
The testnet still proves with Zinc+. Since the studies, zkFOL Plus has added the provers they recommend and a binary-field prover, as [Now in zkFOL Plus](#now-in-zkfol-plus) describes.
{% endhint %}

## The question

zkFOL, following the papers of Gabbay and Mendelsohn, turns a predicate into whole-number equations, which Zinc+ checks modulo a large prime drawn at random after the data is committed [S]. Most fast provers use a finite field instead, where arithmetic wraps around at a fixed size. Can zkFOL keep its meaning there, and how do such provers compare with Zinc+, whose upstream repository has had no commits since August 2026 [E]?

## What the research established

**Only "and" needs a new form.** zkFOL writes "x = 0 and y = 0" as x² + y² = 0, which over whole numbers holds only when both are zero. In a finite field a sum of squares can wrap to zero: modulo 5, 1² + 2² = 5, which is 0 [E]. Zinc+'s huge random prime makes this vanishingly unlikely [A]. "Or" and equality carry over, so only "and" must be rebuilt; the finite-field report does so for prime and binary fields, with theorems checked by computer on small cases [A, E].

**Range checks are essential.** A finite-field proof keeps zkFOL's meaning only if nothing wraps: every value is range-checked below the prime, the trace is shorter than the prime, and no equation's two sides differ by as much as the prime [A]. In control runs without the added range checks, Plonky3 accepted 22 forged proofs and Stwo 26; with them, all were refused [E].

**A faster shape, for Zinc+ too.** For Zinc+, zkFOL emits one large equation per statement. One equation per condition, plus selector columns that record which case of an "or" holds, about halved Zinc+'s prove time on the longest example (2,062.1 ms to 992.8 ms at 8,192 rows), with proofs 5% to 7% larger and the same verdicts on 2,520 random forgeries [E, env P]. Short examples gain less. The backend study's comparison below uses this shape throughout.

## What the backend study measured

Nine real zkFOL examples of 8 to 8,192 rows ran on Zinc+ and on three candidates that fit zkFOL's in-process Rust setup: Plonky3, StarkWare's Stwo, and halo2 in its Zcash implementation. On the longest example:

| Prover | Field | Privacy | Prove time, ms | Proof size, kB |
| --- | --- | --- | --- | --- |
| Zinc+ | Whole numbers | None | 898 | 356 |
| Plonky3 | Goldilocks | Optional | 68 off, 224 on | 316 off, 524 on (largest 532) |
| Plonky3 | KoalaBear | Optional | 46 off, 125 on | 284 off, 488 on |
| Stwo | Mersenne31 | None in its core | 72 | 249 |
| halo2 | Pallas | Always on | 4,911 | 9.7 |

All [E, env Q]: Fibonacci by registers modulo 7,919 over 8,192 rows in the new shape; medians on four threads; Plonky3 at 100 proven bits, Stwo at 100 bits by the study's argued unique-decoding count, halo2 at about 127 bits, Zinc+ at zkFOL's settings; raw proof sizes, 1 kB = 1,000 bytes.

Per core the gap is smaller, as Zinc+ does not speed up with more threads [E, env Q]: private at 100 proven bits, Plonky3 on Goldilocks took 537 ms on one thread against Zinc+'s 890 to 969 ms, 1.7x to 1.8x faster [E, env R]. On examples of 8 to 128 rows it takes 26 to 44 ms on four threads, the band Zinc+ occupies without privacy (24 to 40 ms) [E, env Q].

Of 765 forgery attempts of eight kinds, every prover refused every one aimed at it, Zinc+ included, with no crash [E].

With privacy on, a proof hides the derivation, but not the statement, its public values, the trace length or, until cell bounds come from zkFOL's types rather than from the witness, roughly how large the hidden values are [A]. halo2's privacy claim is the strongest [S]; Plonky3's is statistical, with the argument for zkFOL's use still to be written [S, A]; Stwo has no zero-knowledge mode in its core [S, E], and the study's own blinding mode is not proven zero-knowledge [A]. No privacy property was tested empirically [E].

## Will the proofs fit on chain?

An input's proof field holds at most 65,535 bytes; a larger proof travels in the block's [proofs section](../overview/boxes-predicates-and-proofs.md#three-ways-to-carry-the-proof) (version 2), which the node does not count against the 512 KiB block-size limit and caps separately at 2,048,576 bytes [S]. Even compressed, Zinc+'s proof of the register example in the one-equation shape fits an input only up to 512 rows [S]. Only halo2 fit every measured proof in the field, at 6.4 to 28.6 kB [E, env Q]. On the register example at 1,024 to 8,192 rows, Plonky3 on Goldilocks at proven settings makes proofs of 237 to 316 kB without privacy and 413 to 532 kB with it [E, env Q]. The private ones are 79% to 101% of 512 KiB, and three of the largest fit in one block's proofs section, subject to the block cost limit. Compression of these proofs was not measured, and where private proofs travel is an open design decision for the project.

## What the study recommends

* **Plonky3 on Goldilocks as the default prover.** It is fast, private on demand and runs in-process in Rust, as Zinc+ does. Goldilocks proved all nine examples in the new shape (six of nine in the one-equation shape) [E] and is the only common small field that holds zkFOL's 32-bit numbers directly [A]; one further example, built on 6,942-bit numbers, fits no new prover [A]. Plonky3's main repository has had no commits since 26 October 2026 [E], so the study advises pinning a known-good commit.
* **Stwo as a ready backup.** It is about as fast at proven settings and has the most active upstream [E], but no zero-knowledge mode in its core.
* **halo2 for private proofs that must go on chain.** Its proofs are small and always private, but on four threads it proved the longest example 5.5x slower than Zinc+ [E, env Q], so it suits small contract proofs [A].

## Now in zkFOL Plus

[zkFOL Plus](https://github.com/Modulus-zkFOL/zkFOL-Plus) now ships the provers the study recommends [S]. Plonky3 is its default and proves over Goldilocks or KoalaBear, and Stwo and halo2 stand by as backups. Plonky3 and halo2 keep the witness private when asked. Such a proof states how large each hidden number may be, and those limits come from the rule and its public values alone, so they say nothing about the numbers themselves [S]. zkFOL Plus also compiles logic to a binary field and proves it there with Binius64, which checks a rule on yes-or-no values 64 rows at once. Each of these four provers works at 100 bits of security or more, and takes the faster shape described above, one equation per condition [S].

| Prover | Field | Private proofs | Numbers compared | Longest trace |
| --- | --- | --- | --- | --- |
| Plonky3 | Goldilocks | Yes | Up to 62 bits | 1,048,576 rows |
| Plonky3 | KoalaBear | Yes | Up to 30 bits | 262,144 rows |
| Stwo | Mersenne31 | No | Up to 30 bits | 65,536 rows |
| halo2 | Pallas | Yes | Up to 62 bits | 8,192 rows |
| Binius64 | Binary, 2¹²⁸ elements | No | Up to 62 bits | 16,384 rows |

The longest traces are at 100 bits of security, on the register example [E, env T]. On the 31-bit fields and on Binius64 a wider rule takes fewer rows, as does a private proof on KoalaBear, and halo2 reads a list on up to 256 rows [S]. The timings below are medians with each prover called as a user calls it [E, env T]. The time lock is a contract-sized rule from the zkFOL Plus examples, and the 8,192 rows are the register example:

| Prover | Time lock | Check | Proof | 8,192 rows | Check | Proof |
| --- | --- | --- | --- | --- | --- | --- |
| Zinc+ | 13 ms | 2 ms | 48 kB | 1,634 ms | 41 ms | 343 kB |
| Plonky3, Goldilocks | 32 ms | 3 ms | 97 kB | 108 ms | 8 ms | 269 kB |
| Plonky3, KoalaBear | 38 ms | 3 ms | 87 kB | 86 ms | 8 ms | 258 kB |
| Stwo | 18 ms | 1 ms | 80 kB | 73 ms | 3 ms | 208 kB |
| halo2 | 70 ms | 7 ms | 2.2 kB | 2,054 ms | 64 ms | 4.3 kB |
| Binius64 | 2.6 ms | 0.5 ms | 12.5 kB | 180 ms | 99 ms | 155 kB |
| Plonky3, Goldilocks, private | 50 ms | 7 ms | 220 kB | 404 ms | 16 ms | 569 kB |
| Plonky3, KoalaBear, private | 52 ms | 7 ms | 208 kB | 284 ms | 14 ms | 488 kB |
| halo2, private | 135 ms | 7 ms | 4.4 kB | 6,145 ms | 73 ms | 11.9 kB |

On a contract-sized rule Binius64 is the fastest of all, with the smallest proofs after halo2, and on long traces Plonky3 and Stwo lead [E, env T]. Zinc+ proves the one-equation shape here, and the study timed its prototypes another way, so compare figures within one table. The [zkFOL Plus README](https://github.com/Modulus-zkFOL/zkFOL-Plus#readme) says how to choose a prover.

## What this means for the testnet

Nothing changes yet. The testnet proves and verifies with Zinc+, and as [Status and limits](../overview/status-and-limits.md) says, its proofs are not zero-knowledge: treat anything in a witness as public.

## The full reports

* [The finite-field report](https://github.com/Modulus-zkFOL/zkFOL-Plus/blob/main/analysis/FINITE_FIELDS.md): the mathematics, the safety conditions and the new constraint shape.
* [The backend study](https://github.com/Modulus-zkFOL/zkFOL-Plus/blob/main/analysis/BACKENDS.md): every measurement, the forgery suites, privacy and proof sizes.

## How the figures were measured

The figures here come from benchmarks rather than from testnet rehearsals. [E] marks a figure executed, [S] one read in a source and [A] one argued. Windows: P, the finite-field study, run alongside other jobs, so its absolute times are upper bounds; Q, the backend benchmark's quiet window on 21 December 2026, in which differences below about 1.5x are noise; R, spot checks later that day; T, the provers that zkFOL Plus ships, on 23 December 2026. All ran on the same kind of shared cloud machine: Intel Xeon @ 2.30 GHz, 4 vCPUs with AVX-512, 15.7 GiB RAM, Ubuntu 24.04.5, Linux 6.18.44. The studies measured no trace longer than 8,192 rows.
