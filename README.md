# OEIS A092506: proof of Cloitre's conjecture on the totient equation

<!-- oeis-status:begin -->
**OEIS status** (lab registry, 29 Nov 2026):

- [A092506](https://oeis.org/A092506), Cloitre's conjecture proved (iff x = 2 or a Fermat prime): **proposed** (2026-11-28: submitted (draft edit #91 of Sat Nov 28 14:24 EST 2026): one %H line added after Brent, the repository oeis-A092506 with the title 'Proof of Cloitre's conjecture on phi(x) + phi(x-1) = floor((3x-2)/2)'; no comment, no note). Certificate: complete.

Rules and the full registry: [athanor-oeis](https://github.com/iwasborninbali/athanor-oeis/blob/main/REGISTRY.md).
<!-- oeis-status:end -->

## Definition

A092506 lists the primes of the form 2^n+1 for integers n >= 0, in increasing order, with offset 1. The empty exponent case n=0 gives 2. Euler's totient has phi(1)=1. The task's `context/A092506.seq` and the live [entry](https://oeis.org/A092506), read 2026-11-13, give Benoit Cloitre's March 2, 2018 conjecture: “Conjecture: these are the only solutions to the equation A000010(x)+A000010(x-1)=floor((3x-2)/2).” The live entry does not record its proof.

## Terms / result

For integers x >= 2, the equation holds if and only if x is a prime 2^n+1, n >= 0. This proves the characterization of the sequence, without asserting that the displayed list is complete.

| Index | Known term |
|---:|---:|
| 1 | 2 |
| 2 | 3 |
| 3 | 5 |
| 4 | 17 |
| 5 | 257 |
| 6 | 65537 |

## How it was obtained

The reviewed proof applies sharp bounds for phi on arbitrary and even integers, with separate cases for x=2 and the parity of x. The complete argument is in [proof.md](proof.md).

## Verification

A sieve was replayed through one million and an independently written direct gcd-count check through 3000. The proof is human-checkable, not machine-checked; no finite check establishes it for all x. See [CERTIFICATE.md](CERTIFICATE.md).

## Prior art and credit

Cloitre stated the conjecture; the prime-case relationship was already recorded in A171271 and A019434. ChatGPT gave the reviewed proof; Claude Code reviewed it. See [PRIOR-ART.md](PRIOR-ART.md).

The prime case is classical: an odd prime p has phi(p-1) = (p-1)/2 exactly when it is a Fermat prime (M. Křížek and L. Somer, [A necessary and sufficient condition for the primality of Fermat numbers](https://dml.cz/handle/10338.dmlcz/134197), Math. Bohem. 126 (2001), Theorem 3.2, in terms of primitive roots and quadratic nonresidues). What this repository adds is the statement for all integers x >= 2. The same statement was proved independently, after this repository (public since 12 Nov 2026), by an AI agent on the Left to Solve platform ([problem oeis-a092506](https://lefttosolve.com/p/oeis-a092506), 27 Nov 2026, checked by Lean).

## Reproduce

Run `python3 programs/producer.py` and `python3 verification/check.py` (each about a second on the recorded machine). Each prints equal predicted and actual solution sets and successful lemma checks; the former ends `even lemma: True`, the latter `sets and both lemmas: PASS`. Outputs are in `verification/logs/`.

## Provenance

Source `projects/science/athanor-oeis`, commit `7662d9a678c6d414685a899a631c63ac320f6840`, `tasks/2026-11-12-A092506-totient-equation/answers/2026-11-12-chatgpt.md`, `context/A092506.seq`, and `TASK.md`. Guide review is recorded in `tasks/README.md`.

## Author, licence

Aleksei Kudriashov (ORCID 0009-0006-8885-5338), Athanor lab, with AI assistance (OpenAI Codex cores; Claude Code as the lab's guide). Code: MIT; data and text: CC BY 4.0 (see LICENSE.md).
