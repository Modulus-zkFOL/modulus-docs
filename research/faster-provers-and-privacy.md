---
description: What two studies found about running zkFOL on faster provers with privacy, and what it means for the testnet.
---

# Faster provers and privacy

Every proof on the Modulus testnet is made with Zinc+. In December 2026 two studies asked whether zkFOL could run on faster, actively maintained proof systems, ideally with privacy. Labels such as [E, env Q] are explained [at the end](#how-the-figures-were-measured).

{% hint style="info" %}
Nothing on the testnet changes as a result. The studies recommend a direction, and no new prover has been adopted.
{% endhint %}

## The question

zkFOL, following the papers of Gabbay and Mendelsohn, turns a predicate into whole-number equations, which Zinc+ checks modulo a large prime drawn at random after the data is committed [S]. Most fast provers use a finite field instead, where arithmetic wraps around at a fixed size. Can zkFOL keep its meaning there, and how do such provers compare with Zinc+, whose upstream repository has had no commits since August 2026 [E]?

## What the research established

**Only "and" needs a new form.** zkFOL writes "x = 0 and y = 0" as x² + y² = 0, which over whole numbers holds only when both are zero. In a finite field a sum of squares can wrap to zero: modulo 5, 1² + 2² = 5, which is 0 [E]. Zinc+'s huge random prime makes this vanishingly unlikely [A]. "Or" and equality carry over, so only "and" must be rebuilt; the finite-field report does so for prime and binary fields, with theorems checked by computer on small cases [A, E].

**Range checks are essential.** A finite-field proof keeps zkFOL's meaning only if nothing wraps: every value is range-checked below the prime, the trace is shorter than the prime, and no equation's two sides differ by as much as the prime [A]. In control runs without the added range checks, Plonky3 accepted 22 forged proofs and Stwo 26; with them, all were refused [E].

**A faster shape, for Zinc+ too.** zkFOL emits one large equation per statement. One equation per condition, plus selector columns that record which case of an "or" holds, about halved Zinc+'s prove time on the longest example (2,062.1 ms to 992.8 ms at 8,192 rows), with proofs 5% to 7% larger and the same verdicts on 2,520 random forgeries [E, env P]. Short examples gain less. The comparison below uses this shape throughout.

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

An input's proof field holds at most 65,535 bytes; a larger proof travels in the block's [proofs section](../overview/boxes-predicates-and-proofs.md#three-ways-to-carry-the-proof) (version 2), which the node does not count against the 512 KiB block-size limit and caps separately at 2,048,576 bytes [S]. Even compressed, Zinc+'s proof of the register example in today's shape fits an input only up to 512 rows [S]. Only halo2 fit every measured proof in the field, at 6.4 to 28.6 kB [E, env Q]. On the register example at 1,024 to 8,192 rows, Plonky3 on Goldilocks at proven settings makes proofs of 237 to 316 kB without privacy and 413 to 532 kB with it [E, env Q]. The private ones are 79% to 101% of 512 KiB, and three of the largest fit in one block's proofs section, subject to the block cost limit. Compression of these proofs was not measured, and where private proofs travel is an open design decision for the project.

## What the study recommends

* **Plonky3 on Goldilocks as the default prover.** It is fast, private on demand and runs in-process in Rust, as Zinc+ does. Goldilocks proved all nine examples in the new shape (six of nine in today's) [E] and is the only common small field that holds zkFOL's 32-bit numbers directly [A]; one further example, built on 6,942-bit numbers, fits no new prover [A]. Plonky3's main repository has had no commits since 26 October 2026 [E], so the study advises pinning a known-good commit.
* **Stwo as a ready backup.** It is about as fast at proven settings and has the most active upstream [E], but no zero-knowledge mode in its core.
* **halo2 for private proofs that must go on chain.** Its proofs are small and always private, but on four threads it proved the longest example 5.5x slower than Zinc+ [E, env Q], so it suits small contract proofs [A].

## What this means for the testnet

Nothing changes yet. The testnet proves and verifies with Zinc+, and as [Status and limits](../overview/status-and-limits.md) says, its proofs are not zero-knowledge: treat anything in a witness as public.

## The full reports

* [The finite-field report](https://github.com/Modulus-zkFOL/zkFOL/blob/main/analysis/FINITE_FIELDS.md): the mathematics, the safety conditions and the new constraint shape.
* [The backend study](https://github.com/Modulus-zkFOL/zkFOL/blob/main/analysis/BACKENDS.md): every measurement, the forgery suites, privacy and proof sizes.

## How the figures were measured

The figures here come from the studies' benchmarks rather than from testnet rehearsals. [E] marks a figure executed in the studies, [S] one read in a source and [A] one argued. Windows: P, the finite-field study, run alongside other jobs, so its absolute times are upper bounds; Q, the backend benchmark's quiet window on 21 December 2026, in which differences below about 1.5x are noise; R, spot checks later that day. All ran on one shared cloud machine: Intel Xeon @ 2.30 GHz, 4 vCPUs with AVX-512, 15.7 GiB RAM, Ubuntu 24.04.5, Linux 6.18.44. No trace longer than 8,192 rows was measured.
