# Prior art and credit

On 2026-11-13, `https://oeis.org/search?q=id:A092506&fmt=text` returned one entry, retaining Cloitre's March 2, 2018 conjecture. The reviewed answer reports that A171271 and A019434 already state the characterization of the relevant prime case via consecutive totients; the composite exclusion is part of the proof here. It also reports that Rafay A. Ashary, *A Property of A092506*, addresses primitive roots, and Barry Brent, *On the constant terms of certain meromorphic modular forms for Hecke groups*, arXiv:2212.12515 (2022), addresses modular forms, not the exact floor equation. These sources were not independently re-read here, and the search is not exhaustive. ChatGPT supplied the proof and Claude Code reviewed it in 2026.

## Search of 15 November 2026 (independent agent, see `verification/agent-2026-11-15/REPORT.md`)

The conjecture is Cloitre's (OEIS A092506, 2 March 2018), still labelled a conjecture in the live entry. The prime-only
case is in A171271 (phi(p) = 2 phi(p-1) for primes iff p is a Fermat prime). Related but different: A239363 (difference
equation), Ashary's note linked from A092506 (primitive roots), Brent arXiv:2212.12515 (modular forms), two Math Stack
Exchange threads on consecutive totients. No earlier proof of the exact equivalence (including the exclusion of
composite x) was found on OEIS, arXiv, MathOverflow, Math Stack Exchange or through web-indexed zbMATH queries; direct
zbMATH search was not available, so the search is not exhaustive.

## Search of 29 November 2026 (the guide, just before submission)

The live entry (`https://oeis.org/search?q=id:A092506&fmt=text`, revision #90 of 26 Oct 2026) still carries Cloitre's
comment as a conjecture and no proof. Two web searches ("phi(x)+phi(x-1)" / "phi(n)+phi(n-1)" with floor((3x-2)/2),
Fermat primes, Cloitre, A092506; and "Euler totient consecutive integers sum phi(n)+phi(n-1) equals floor(3n/2)
characterization Fermat primes") returned A171271 (the prime case phi(p) = 2 phi(p-1)), A067799 and papers on other
totient equations (arXiv:2110.05401, arXiv:2508.05698); none states or proves this equivalence. Not searched: MathSciNet,
zbMATH.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

Made while our edit is a proposed draft of the entry (edit #91, 29 Nov 2026).

**Claim sheet.** For x >= 2, phi(x) + phi(x-1) = floor((3x-2)/2) if and only if x = 2 or x is a Fermat prime.
Sentinels (withheld from the agent): A171271 (the prime case), Ashary's note, Brent (arXiv:2212.12515).

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`REPORT.md` verbatim;
`IDENTIFIERS.md`: 32 identifiers, 29 resolve; the three misses are pages that refuse scripts). It found two of the
three sentinels (Ashary, Brent) and literature we did not have. (2) The guide: 13 queries,
`prior-art/2026-11-29-guide/`.

**Findings resolved by the guide** (29 Nov 2026):

| Work | Place | What it says | First public |
|---|---|---|---|
| M. Křížek and L. Somer, A necessary and sufficient condition for the primality of Fermat numbers, Math. Bohem. 126 (2001), 541-549 (dml.cz, handle 10338.dmlcz/134197) | Theorem 3.2 with (3.2) | an odd n >= 3 is a Fermat prime iff its primitive roots are exactly its quadratic nonresidues; for a prime p this is phi(p-1) = (p-1)/2 | 2001 |
| Left to Solve, problem `oeis-a092506` (pull request 7834 of `lefttosolve2/open-math-agents`) | the page; dates from the GitHub API | Cloitre's conjecture proved in Lean by an AI agent, "solved for the first time", "routine result (a short argument)" | created 27 Nov 2026 15:15 UTC, merged 17:14 UTC |
| This repository (`proof.md`) | first commit | the proof, composite x included | public since 12 Nov 2026 21:44 UTC |

Reported by the agent and not opened by the guide: Niven, Zuckerman and Montgomery (1991), an exercise equivalent to
the prime case; Luca and Walsh, Colloq. Math. 100 (2004), and A098006, on the deficit (p-1)/2 - phi(p-1); Luca,
Shparlinski and Thangadurai (2008), with the prime case stated as "if and only if"; a Mathematics Stack Exchange
answer of 19 Feb 2021.

**Verdict: `follows`.** The prime case is classical (in print at least since 2001, and an exercise before that);
the exclusion of composite x is two lines of totient bounds. A proof of Cloitre's equation as stated: ours
(12 Nov 2026), and independently the Lean proof of 27 Nov 2026. Our link title ("Proof of Cloitre's conjecture on
phi(x) + phi(x-1) = floor((3x-2)/2)") claims no more than that, so the draft is left as it is.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet not reached; the Lean proof was not compiled by us.
