> **Unverified report of a ChatGPT agent** (thread `prior-art-a092506`, sent 2026-11-29T09:44:54Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll read the OEIS entry first, then search under both the original equation and equivalent formulations involving the maximal totient of consecutive integers. I’ll distinguish an independently published proof from an elementary consequence of established results, and record access and coverage limitations explicitly.

The approved OEIS snapshot still labels Cloitre’s equation a conjecture. The linked 2016 proof concerns a different primitive-root characterization. I’ve also verified that the totient equation follows directly from classical bounds; I’m now checking whether that equality case was explicitly published elsewhere.

I found a substantial earlier result: Křížek and Somer’s 2001 paper proves the Fermat-prime characterization in terms of primitive roots, and its proof explicitly establishes the totient equality needed for the odd-prime case. A separate 2004 OEIS entry encodes the same quantity as a zero deficit. I’ll trace those sources backward and forward before deciding how they affect the verdict.

# **Independent prior-art report: OEIS A092506**

****Subject:**** Benoit Cloitre’s conjecture of 2 March 2018 concerning the sum of Euler’s totients at consecutive integers.

****Search date:**** 29 November 2026.

****Independence:**** Athanor publications, repositories, submissions, and identifiable mirrors of the lab's work have been excluded as evidence of independent prior art.

****Principal result:**** I found independent mathematical literature dating back to at least 1991 containing an equivalent characterization for odd primes, and a published proof from 2001. I did not locate an independent publication stating and proving Cloitre’s complete equation in its original floor-function formulation.

****Verdict:** `follows`**.**** The mathematical substance is established, and the complete conjecture is an elementary consequence of classical totient identities.

The mathematical conclusion has high confidence. The negative bibliographical conclusion has lower confidence because some databases and historical records were inaccessible.

## **1. Vocabulary**

The following vocabulary was used to expand the search beyond the wording of A092506.

| Area | Vocabulary and notation |
| --- | --- |
| Arithmetic functions | Euler totient, Euler's phi function, Euler function, totient function, Euler indicator, $\phi,\varphi,\Phi$ |
| Consecutive arguments | Consecutive totients, adjacent totients, successive integers, consecutive values of arithmetic functions |
| Equations | $\phi(n)+\phi(n-1)$, $\phi(n)+\phi(n+1)$, linear equations with the Euler totient function |
| Extremal problems | Upper bound, sharp inequality, maximum, equality case, extremal totient |
| Fermat numbers | Fermat primes, Fermat numbers, primes of the form $2^n+1$, Fermat prime characterizations |
| Related prime families | Mersenne primes, primes preceding or following powers of two |
| Group theory | Primitive roots, generators of cyclic groups, multiplicative groups, reduced residue systems |
| Quadratic residues | Quadratic nonresidues, quadratic non-residues, nonquadratic residues, QNRNP |
| Finite fields | Non-square non-primitive elements, NSNP, primitive elements |
| Deficit functions | Cototient, $n-\phi(n)$, $(p-1)/2-\phi(p-1)$, zero deficit |
| Geometry | Constructible regular polygons, Gauss–Wantzel theorem |
| French | Indicatrice d’Euler, fonction phi, entiers consécutifs, nombres premiers de Fermat |
| German | Eulersche Phi-Funktion, aufeinanderfolgende Zahlen, Fermatsche Primzahlen |
| Russian | Функция Эйлера, соседние числа, последовательные числа, простые числа Ферма |
| Classification | MSC 11A25, 11A41, additionally 11A07, 11A15, 11N69 and 11T30 |

The most productive change of vocabulary was from ****consecutive totient sums**** to ****quadratic nonresidues that are not primitive roots****.

For an odd prime $p$, define

$$
g(p)=\frac{p-1}{2}-\phi(p-1).
$$

This function is an established object of study and is exactly the deficit in Cloitre’s equation restricted to odd primes.

## **2. Search log**

### **Counting convention**

The search interface returned selected records rather than reliable database-wide hit counts. Accordingly:

- ****Displayed**** means records returned to the search session, not the total number indexed.
- ****Screened**** means the available titles and excerpts were examined; it does not mean that every full text was read.
- ****Blocked**** means access failed, not that the source contained no relevant material.
- Queries separated by semicolons in a cell were submitted as separate searches in a batch.

Where an exact aggregate count was not reliably available, I have marked it as unrecorded rather than inventing one.

### **2.1. OEIS and numerical fingerprints**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| S01 | OEIS | `https://oeis.org/A092506` | 1 | Entry | F1 |
| S02 | OEIS internal format | `https://oeis.org/A092506/internal` | 1 | Entry | F1 |
| S03 | OEIS history | `https://oeis.org/history?seq=A092506` | Blocked | 0 | Undetermined |
| S04 | OEIS cross-references | `A019434`; `A000010`; `A000040`; `A000051`; `A000215`; `A003401` — direct entry requests | Partial; repeated 403 errors | A003401 internal text; some indexed excerpts | F10 |
| S05 | A092506 links | Ashary paper; Brent paper; MathWorld Fermat Prime; MathWorld Fermat Number | 4 | 4 | F11–F13 |
| S06 | OEIS numerical search | `2,3,5,17,257,65537` | Blocked | 0 | Undetermined |
| S07 | OEIS numerical search | `5,17,257,65537` | Blocked | 0 | Undetermined |
| S08 | OEIS shifted sequence | `1,2,4,16,256,65536` | Blocked | 0 | Undetermined |
| S09 | OEIS differences | `1,2,12,240,65280` | Blocked | 0 | Undetermined |
| S10 | OEIS keyword search | `totient consecutive sum` | Blocked | 0 | Undetermined |
| S11 | Web-indexed OEIS | `site:oeis.org "2, 3, 5, 17, 257, 65537"`; `site:oeis.org "3, 5, 17, 257, 65537"`; `site:oeis.org "1, 2, 4, 16, 256, 65536" totient`; `site:oeis.org "1, 2, 12, 240, 65280"` | Pooled | Screened | Known Fermat-prime sequences |
| S12 | Web-indexed OEIS | `site:oeis.org "totient" "Cloitre" "Mar 02 2018"`; `site:oeis.org "totient" "phi(n-1)" "sum"`; `site:oeis.org "totient" "phi(n+1)" "sum"` | Pooled | Screened | F1, F14 |
| S13 | Plain numerical fingerprints | `"2, 3, 5, 17, 257, 65537"`; `"5, 17, 257, 65537"` | Pooled | Screened | No separate proof identified |
| S14 | Related OEIS entries | Direct requests for A098006, A176095, A159611, A286268, A092693 | 4 accessible; A159611 blocked | 4 | F6, F10, F15 |

The numerical fingerprint searches were particularly noisy because the five known Fermat primes occur in numerous mathematically distinct sequences.

### **2.2. Mathematical literature and indexes**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| S15 | General web | `totient "consecutive" "Fermat" sum phi`; `"A092506" totient Cloitre proof`; `"totient" "consecutive integers" sum upper bound` | Pooled | Screened | F1; excluded lab material |
| S16 | General web | `"phi(n)" "phi(n+1)" "3" totient sum Fermat`; `"totient" "consecutive" "3n" sum maximum` | Pooled | Screened | No independent exact proof |
| S17 | Full-text web index | `"sum of consecutive totients" OR "sum of two consecutive totients" OR "sum of consecutive Euler"`; `"totient" ("consecutive integers" OR "consecutive values") (maximum OR inequality OR bound OR sum)`; `"phi(n)+phi(n-1)" OR "phi(n)+phi(n+1)" totient` | Pooled | Screened | F16 |
| S18 | Full-text web index | `"totient" "sum" "consecutive" "Fermat primes"` | 8 displayed | 8 screened | Related literature |
| S19 | Full-text web index | `"totient" ("3n/2" OR "3n / 2" OR "3(n-1)/2" OR "3/2") ("consecutive" OR "phi(n+1)" OR "phi(n-1)")` | 9 displayed | 9 screened | F6 |
| S20 | zbMATH Open | `site:zbmath.org "totient" "consecutive" "sum"`; `site:zbmath.org "Linear equations with the Euler totient function"` | Pooled | Screened | F16 |
| S21 | zbMATH native | `https://zbmath.org/?q=an%3A0993.11002`; linked Luca–Walsh record | Blocked | 0 | Metadata obtained through other indexes |
| S22 | arXiv, all years | `"totient" "consecutive" "sum" site:arxiv.org`; `site:arxiv.org "totient" "consecutive" "linear equations"`; `site:arxiv.org "A092506"` | Pooled | Screened | F12, F16 |
| S23 | arXiv native | `consecutive totients`, all fields, all years | 8 | 8 abstracts | No direct match |
| S24 | arXiv, recent | `consecutive totients`, submitted 2024-11-29 through 2026-11-29 | 1 | 1 abstract | 0 direct |
| S25 | arXiv, recent | `site:arxiv.org "consecutive totients"`; 731-day filter | Pooled | Screened | 0 direct |
| S26 | Google Scholar | `consecutive totients sum` | Blocked | 0 | Undetermined |
| S27 | Web-indexed Scholar and citation indexes | `site:scholar.google.com "Linear equations with the Euler totient function"`; same title restricted separately to `semanticscholar.org` and `openalex.org` | Pooled | Screened | F16 |
| S28 | Full-text index | `"Linear equations with the Euler totient function" Luca Stanica` | 9 | 9 screened; paper opened | F16 |
| S29 | Full-text index | `"Luca" "Walsh" "totient" "(p-1)/2"`; `"totient" "Fermat primes" "Luca" "Walsh"` | 9 displayed | Screened | F5 |
| S30 | Full-text index | `"On the number of nonquadratic residues which are not primitive roots"` | 10 | Screened; paper opened | F5, F17 |
| S31 | Full-text index | `"quadratic nonresidues" "Fermat primes" "primitive roots"` | 9 | Screened; textbooks inspected | F2, F3 |
| S32 | DML-CZ | `"A necessary and sufficient condition for the primality of Fermat numbers" Krizek Somer` | 6 | Screened; paper opened | F3 |
| S33 | Forward citation search | `"A necessary and sufficient condition for the primality of Fermat numbers" cited` | Pooled | Relevant works opened | F4 |
| S34 | Forward citation search | `"Quadratic non-residues versus primitive roots modulo" Luca Shparlinski Thangadurai` | Pooled | Full text inspected | F8 |
| S35 | Backward citation search | `"On the number of quadratic non-residues that are not primitive roots" Robbins` | Pooled | Citation metadata inspected | F17 |
| S36 | Forward/backward citations | Luca–Walsh paper's MaRDI and OpenAlex linked records | 7 and 4 listed citing works respectively | Citation lists and selected works | F7, F8, F17 |
| S37 | Full-text index | `"Distribution of quadratic non-residues which are not primitive roots" Gun 2005` | Pooled | Paper opened | F7 |
| S38 | Recent research | `"consecutive non-square" "Cohen" 2026`; 731-day filter | Pooled | Preprint opened | F9 |
| S39 | Recent arXiv, expanded vocabulary | `site:arxiv.org ("quadratic nonresidues" OR "non-square non-primitive") ("primitive roots" OR "Fermat primes")`; 731-day filter | Pooled | Screened | F9 |

### **2.3. Community sources, repositories and other languages**

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| S40 | A-number citations | `"A092506" -site:oeis.org -athanor -kudriashov` | Pooled | Screened | F12; other unrelated uses |
| S41 | MathOverflow | `site:mathoverflow.net totient consecutive sum maximum` | Pooled | Screened | No exact match |
| S42 | MathOverflow | `site:mathoverflow.net ("totient" OR "phi") ("Fermat prime" OR "consecutive") ("sum" OR "quadratic nonresidue")` | 7 | 7 screened | No exact match |
| S43 | Mathematics Stack Exchange | `site:math.stackexchange.com totient consecutive sum Fermat prime OR maximum` | Pooled | Screened | Related questions |
| S44 | Mathematics Stack Exchange | `site:math.stackexchange.com "quadratic nonresidue" "Fermat prime" "primitive root"` | Pooled | Relevant discussion opened | F18 |
| S45 | SeqFan | `site:list.seqfan.eu ("A092506" OR "Cloitre" "totient" OR "Fermat prime" "totient")` | No identifiable archive match | Indexed results only | 0 identified |
| S46 | Wikipedia | Euler's totient function, retrieved through S18 | 1 | 1 | F13 |
| S47 | MathWorld | Fermat Prime; Fermat Number, linked from A092506 | 2 | 2 | F13 |
| S48 | Erdős Problems | `site:erdosproblems.com ("totient" OR "Fermat prime")` | Domain blocked | 0 native | Undetermined |
| S49 | GitHub | `site:github.com ("A092506" OR "Cloitre") totient -iwasborninbali -athanor` | Pooled | Screened | No independent exact result |
| S50 | GitHub native code search | `https://github.com/search?q=A092506&type=code` | Restricted | 0 | Undetermined |
| S51 | Zenodo | `site:zenodo.org ("A092506" OR "Cloitre") totient -athanor` | Pooled | Screened | No independent exact result |
| S52 | Zenodo native | `https://zenodo.org/search?q=A092506` | Blocked | 0 | Undetermined |
| S53 | French-language web | `"indicatrice d'Euler" ("entiers consécutifs" OR "nombres premiers de Fermat") somme` | Pooled | Screened | Classical characterizations |
| S54 | German-language web | `"Eulersche Phi-Funktion" ("aufeinanderfolgende" OR "Fermatsche Primzahlen") Summe` | Pooled | Screened | Classical characterizations |
| S55 | Russian-language web | `"функция Эйлера" ("соседних" OR "последовательных" OR "простые числа Ферма") сумма` | Pooled | Screened | No exact proof identified |

Citation chasing was performed in both directions, including through the 2001 Fermat-prime paper and the 2004 Luca–Walsh paper. It was productive, but ****I cannot certify that citation chasing reached the saturation criterion required by the lab****.

## **3. Findings**

### **F1. The original conjecture is already in A092506**

Direct match — conjecture

****Bibliographic record:**** Jorge Coveiro, OEIS A092506, **Prime numbers of the form* $2^n+1$*, 5 April 2004. Conjecture contributed by Benoit Cloitre, 2 March 2018.

****Stable URL:**** [OEIS A092506](https://oeis.org/A092506)

****Location:**** COMMENTS, dated contribution by Cloitre.

****Quotation:****

> Conjecture: these are the only solutions to the equation A000010(x)+A000010(x-1)=floor((3x-2)/2).

****Search rows:**** S01–S03, S12.

****Status:**** `read in full text` — approved entry and internal representation.

****Relation:**** The same statement, presented as a conjecture rather than a theorem.

****First public date:**** 2 March 2018, according to the attributed comment.

The accessible approved version contains the original conjecture and the six known terms:

$$
2,\ 3,\ 5,\ 17,\ 257,\ 65537.
$$

I did not see an independent proof attached to Cloitre’s comment. The pending November 2026 draft could not be independently inspected. The accessible entry is not proof of its absence. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+2

### **F2. Niven, Zuckerman and Montgomery — equivalent characterization, 1991**

Earlier equivalent statement

****Bibliographic record:**** Ivan Niven, Herbert S. Zuckerman and Hugh L. Montgomery, **An Introduction to the Theory of Numbers**, fifth edition, John Wiley & Sons, 1991.

****Stable URL:**** [Digitized fifth edition](https://djvu.online/file/oxBqo3t4xwLxL)

****Location:**** Chapter 3, page 137, Exercise 21.

****Quotation:****

> Prove that every quadratic nonresidue is a primitive root if and only if

The exercise completes this condition by requiring that the odd prime have the Fermat form $2^{2^n}+1$.

****Search rows:**** S31; backward citation from F3.

****Status:**** `read in full text` — relevant exercise inspected.

****Relation:**** The same mathematical characterization restricted to odd primes and expressed through primitive roots. It is an exercise, not a separately printed proof at this location.

****First verified public date:**** 1991. Earlier editions were not examined.

To compare definitions, an odd prime $p$ has $(p-1)/2$ quadratic nonresidues and $\phi(p-1)$ primitive roots. Every primitive root is a quadratic nonresidue.

Consequently, the textbook exercise is equivalent to

$$
\phi(p-1)=\frac{p-1}{2}
\iff p\text{ is a Fermat prime}.
$$

This is the central odd-prime case of Cloitre’s later conjecture. ![](https://www.google.com/s2/favicons?domain=https://djvu.online&sz=32)1991

### **F3. Křížek and Somer — published proof, 2001**

Strongest historical finding

****Bibliographic record:**** Michal Křížek and Lawrence Somer, “A necessary and sufficient condition for the primality of Fermat numbers,” **Mathematica Bohemica**, 126(3), 2001, pp. 541–549.

****Stable URL:**** [DML-CZ bibliographic record and full text](https://dml.cz/handle/10338.dmlcz/134197)

****Location:**** Theorem 3.2; proof on p. 545, particularly equations (3.2) and (3.4).

****Quotation from equation (3.4):****

$$
|M(p)|=\phi(\phi(p))=\phi(p-1)
<\frac{p-1}{2}=|K(p)|.
$$

Here the strict inequality is established for an odd prime $p$ that is not a Fermat prime; intermediate algebra has been omitted.

****Search rows:**** S31–S33.

****Status:**** `read in full text` — theorem, proof and relevant PDF page inspected.

****Relation:**** An equivalent, proved characterization for odd primes, within a more general theorem about odd integers.

****First verified public date:**** 2001. The manuscript was received on 14 July 2000, but that is not evidence of public availability in 2000.

Theorem 3.2 characterizes Fermat primes among all odd integers by equality between the set of primitive roots and the set of quadratic nonresidues.

For the prime case, the authors explicitly establish both sides of the totient characterization:

- Equation (3.2) establishes equality for Fermat primes.
- Equation (3.4) establishes strict inequality for every other odd prime.

Their proof factors

$$
p-1=2^kq
$$

with $q$ odd. If $q>1$, multiplicativity gives

$$
\phi(p-1)=2^{k-1}\phi(q)
<2^{k-1}q=\frac{p-1}{2}.
$$

This is exactly the mathematical argument required for the prime case of the claim sheet.

The paper also points backward to Niven, Zuckerman and Montgomery (F2), and to David M. Burton’s 1998 textbook exercise for an earlier form of the primitive-root result. Thus, it would be inappropriate to claim that the 2001 paper originated the underlying observation in every form. ![](https://www.google.com/s2/favicons?domain=https://dml.cz&sz=32)dml.cz+2

### **F4. Křížek and Somer — collection of Fermat-prime criteria, 2003**

****Bibliographic record:**** Michal Křížek and Lawrence Somer, “17 necessary and sufficient conditions for the primality of Fermat numbers,” **Acta Mathematica et Informatica Universitatis Ostraviensis**, 11(1), 2003, pp. 73–79.

****Stable URL:**** [DML-CZ record](https://www.dml.cz/manakin/handle/10338.dmlcz/120594)

****Location:**** Theorem 1(i), p. 76; Theorem 2(vii)–(viii), p. 77.

****Quotation:****

> The integer $n\geq 3$ is odd and $M(n)=K(n)$.

****Search row:**** S33.

****Status:**** `read in full text` — relevant theorem pages inspected, including their rendered PDF images.

****Relation:**** Republishes the equivalent primitive-root characterization and additional totient-based primality criteria.

****First verified public date:**** 2003.

The article cites F3 as the source of Theorem 1(i). It also states the classical product formula for Euler’s totient and characterizes primality of a Fermat number using its totient.

I did not find Cloitre’s consecutive-totient floor equation among its seventeen criteria. ![](https://www.google.com/s2/favicons?domain=https://www.dml.cz&sz=32)dml.cz+2

### **F5. Luca and Walsh — the exact deficit function, 2004**

Equivalent arithmetic formulation

****Bibliographic record:**** Florian Luca and P. G. Walsh, “On the number of nonquadratic residues which are not primitive roots,” **Colloquium Mathematicum**, 100(1), 2004, pp. 91–93.

****Stable URLs:**** [Full-text paper](https://pdfs.semanticscholar.org/917b/e1ff1bc27d73715bf09f6bd1ae70e19904bc.pdf) · [OpenAlex record](https://openalex.org/works/W2091850109)

****Location:**** Introduction and proof of Theorem 1, p. 91.

****Quotation:****

$$
f(p)=(p-1)/2-\phi(p-1).
$$

The authors subsequently write

$$
f(p)=2^{\alpha-1}(m-\phi(m))
$$

for $p-1=2^\alpha m$, with $m$ odd.

****Search rows:**** S29, S30, S35, S36.

****Status:**** `read in full text`.

****Relation:**** Establishes an arithmetic representation from which the entire odd-prime case immediately follows. Its main theorem concerns positive values of the deficit, rather than its zero set.

****First verified public date:**** 2004; indexed publication date 7 October 2004.

The identity implies

$$
f(p)=0
\iff m=\phi(m)
\iff m=1.
$$

Therefore,

$$
f(p)=0
\iff p-1\text{ is a power of }2.
$$

The paper also reports that Neville Robbins posed a question about the range of this function at the 2002 Western Number Theory Conference in San Francisco.

The question concerned positive integers missing from its range. It was not Cloitre’s conjecture, but it establishes a history of studying the same underlying function well before 2018. ![](https://www.google.com/s2/favicons?domain=https://pdfs.semanticscholar.org&sz=32)pdfs.semanticscholar.org+2

### **F6. OEIS A098006 — the deficit already in the OEIS, 2004**

Existing OEIS representation

****Bibliographic record:**** N. J. A. Sloane, OEIS A098006, 8 September 2004. Relevant comment contributed by T. D. Noe, 13 November 2007.

****Stable URL:**** [OEIS A098006](https://oeis.org/A098006)

****Location:**** NAME, COMMENTS and FORMULA.

****Quotations:****

> (p-1)/2 - phi(p-1) as p runs through the odd primes.

> a(n)=0 for Fermat primes (A019434).

****Search rows:**** S14, S19, S29.

****Status:**** `read in full text`.

****Relation:**** The exact deficit function for the odd-prime restriction of Cloitre’s equation is already catalogued. The quoted comment explicitly states the Fermat-prime-to-zero implication.

****First public dates:**** 8 September 2004 for the sequence; 13 November 2007 for the cited comment.

For $p$ an odd prime,

$$
\begin{aligned}
&\left\lfloor\frac{3p-2}{2}\right\rfloor
-\phi(p)-\phi(p-1)\\
&=\frac{3(p-1)}2-(p-1)-\phi(p-1)\\
&=\frac{p-1}{2}-\phi(p-1).
\end{aligned}
$$

Thus A098006 records precisely this deficit, evaluated at successive odd primes.

There is an important indexing distinction: A098006 records deficit ****values****, whereas A092506 records the corresponding ****arguments**** for which the deficit vanishes, with the additional exceptional solution 2.

The formula section also refers to A159611, whose separate entry I could not access. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

### **F7. Gun et al. — explicit positivity for non-Fermat primes, 2005**

****Bibliographic record:**** Sanoli Gun, B. Ramakrishnan, B. Sahu and R. Thangadurai, “Distribution of quadratic non-residues which are not primitive roots,” **Mathematica Bohemica**, 130(4), 2005, pp. 387–396.

****Stable URL:**** [Author-hosted full text](https://www.hri.res.in/~thanga/papers/paper20.pdf)

****Location:**** Section 1, p. 388, immediately after Theorem 1.1.

****Quotation:****

> When $p$ is not a Fermat prime, then it is clear from the above discussion that

$$
\nu=|K(p)\setminus M(p)|
=(p-1)/2-\varphi(p-1)>0.
$$

****Search rows:**** S36, S37.

****Status:**** `read in full text`. The relevant textual passage was available; a subsequent PDF screenshot request timed out.

****Relation:**** Explicitly establishes the strict inequality for non-Fermat odd primes.

****First verified public date:**** 2005.

The paper also credits Křížek and Somer with the zero-deficit classification. Its principal results concern the distribution of nonresidues that are not primitive roots.

This independently confirms that the relevant totient equality was established and used in subsequent research before Cloitre’s conjecture appeared. ![](https://www.google.com/s2/favicons?domain=https://www.hri.res.in&sz=32)hri.res.in

### **F8. Luca, Shparlinski and Thangadurai — explicit if-and-only-if, 2008**

****Bibliographic record:**** Florian Luca, Igor E. Shparlinski and R. Thangadurai, “Quadratic non-residues versus primitive roots modulo $p$,” **Journal of the Ramanujan Mathematical Society**, 23(1), 2008, pp. 1–8.

****Stable URL:**** [Author-uploaded full text](https://www.researchgate.net/publication/267132569_Quadratic_non-residues_versus_primitive_roots_modulo_p)

****Location:**** Introduction, pp. 1–2.

****Quotation:****

> In particular, $R_p=N_p$ if and only if $p=2^{2^m}+1$ is a Fermat prime.

****Search rows:**** S34, S36.

****Status:**** `read in full text`.

****Relation:**** Explicitly states the equivalent odd-prime characterization, preceded immediately by the formula

$$
\#S_p=\frac{p-1}{2}-\varphi(p-1),
$$

where $S_p$ consists of quadratic nonresidues that are not primitive roots.

****First verified public date:**** 2008.

This source is particularly suitable as a compact independent reference for the odd-prime part of A092506 because the deficit formula and its zero-set characterization occur together. ![](https://www.google.com/s2/favicons?domain=https://www.researchgate.net&sz=32)researchgate.net

### **F9. Cohen — recent generalization to finite fields, April 2026**

Recent related research

****Bibliographic record:**** Stephen D. Cohen, “Consecutive non-square non-primitive pairs in a finite field,” arXiv preprint, 2026.

****Stable URLs:**** [arXiv:2604.21429](https://arxiv.org/abs/2604.21429) · [Full text, version 1](https://arxiv.org/html/2604.21429v1)

****Location:**** Section 1, Introduction and Remark 1.3.

****Quotation:****

> $\theta_q=1/2$ if and only if $q$ is a Fermat prime or $q=9$.

Here

$$
\theta_q=\frac{\phi(q-1)}{q-1}
$$

and $q$ is an odd prime power.

****Search rows:**** S38, S39.

****Status:**** `read in full text`.

****Relation:**** A broader version of the established ratio characterization, now including odd prime powers.

****First public date:**** 23 April 2026.

The exception $q=9$ is not a contradiction to Cloitre’s claim. Cohen considers the multiplicative group of the finite field $\mathbb F_q$, whose order is $q-1$. Cloitre’s equation additionally contains $\phi(q)$.

Indeed,

$$
\phi(9)+\phi(8)=6+4=10,
$$

whereas

$$
\left\lfloor\frac{27-2}{2}\right\rfloor=12.
$$

The preprint’s main research problem concerns pairs of consecutive non-square, non-primitive elements **within a finite field**. It is not directly investigating the sum of totients at consecutive integer arguments.

Nevertheless, it establishes that the equivalent primitive-root vocabulary remains an active area of research in 2026. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

### **F10. Related OEIS characterizations through powers of two**

****Bibliographic records:****

- OEIS A003401, numbers whose Euler totient is a power of two.
- OEIS A176095, the deficit $n-\phi(2n)$.

****Stable URLs:**** [A003401](https://oeis.org/A003401/internal) · [A176095](https://oeis.org/A176095)

****Locations:**** Sequence definitions and comments concerning powers of two.

****Quotation from A003401:****

> Numbers for which phi(n) is a power of 2.

****Search rows:**** S04, S14.

****Status:**** `read in full text` in accessible snapshots.

****Relation:**** Related, established totient characterizations.

A003401 encompasses products of distinct Fermat primes and powers of two. It is not the same sequence as A092506.

A176095 is relevant because

$$
n-\phi(2n)=0
\iff 2n\text{ is a power of }2.
$$

Its zero set supplies the elementary even-argument equality condition needed for Cloitre’s conjecture.

****Public dates:**** A176095 dates to 2010. The accessible material includes A003401 contributions from 1999; its original creation date was not established in this search. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

### **F11. Ashary — a different theorem linked from A092506, 2016**

****Bibliographic record:**** Rafay A. Ashary, **A Property of A092506**, one-page mathematical note, linked from the OEIS contribution dated 13 October 2016.

****Stable URL:**** [A092506, containing the paper link](https://oeis.org/A092506)

****Location:**** The statement and proof of the primitive-root factor characterization.

****Quotation from the associated OEIS comment:****

> any number congruent to a primitive root (mod p) must have at least one prime divisor

****Search row:**** S05.

****Status:**** `read in full text` — linked paper inspected.

****Relation:**** Related only; a different characterization of the same sequence.

****First verified public date:**** 13 October 2016, according to its OEIS attribution.

The note concerns whether integers that are primitive roots modulo a prime must have primitive-root prime divisors. Although its argument uses properties of Fermat primes, it is not a proof of the consecutive-totient equation. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)oeis.org+1

### **F12. Brent — an independent work citing A092506, 2022**

****Bibliographic record:**** Barry Brent, “On the constant terms of certain meromorphic modular forms for Hecke groups,” arXiv preprint, 2022.

****Stable URL:**** [arXiv:2212.12515](https://arxiv.org/html/2212.12515v1)

****Location:**** Main discussion of the sequence and reference [12].

****Quotation:****

> The On-Line Encyclopedia of Integer Sequences, A092506

****Search rows:**** S05, S22, S40.

****Status:**** `read in full text`.

****Relation:**** Related only; the sequence arises in the study of meromorphic modular forms.

****First public date:**** December 2022.

The paper provides an independent citation of A092506 but does not supply the requested totient-equation proof. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

### **F13. Classical totient identities and Fermat-prime definitions**

****Bibliographic records:****

- Eric W. Weisstein, “Fermat Prime,” **MathWorld**.
- Eric W. Weisstein, “Fermat Number,” **MathWorld**.
- “Euler's totient function,” **Wikipedia**.

****Stable URLs:**** [Fermat Prime](https://mathworld.wolfram.com/FermatPrime.html) · [Fermat Number](https://mathworld.wolfram.com/FermatNumber.html) · [Euler's totient function](https://en.wikipedia.org/wiki/Euler%27s_totient_function)

****Location:**** Fermat-prime definitions, Euler’s product formula, and the discussion of constructible polygons.

****Quotation from Wikipedia:****

> The primes that are one more than a power of 2 are called Fermat primes

****Search rows:**** S05, S18, S46, S47.

****Status:**** `read in full text` — relevant sections.

****Relation:**** Classical results sufficient to derive the complete claim, rather than direct evidence of its previous publication.

****First public dates:**** Not determined for the individual online articles. The underlying mathematical identities substantially predate the modern sources.

In particular, Euler’s formula is

$$
\phi(n)=n\prod_{\substack{r\mid n\\r\text{ prime}}}
\left(1-\frac1r\right).
$$

The same formula is also printed in the peer-reviewed sources F3 and F4, so the mathematical argument need not rely on encyclopedic web pages. ![](https://www.google.com/s2/favicons?domain=https://mathworld.wolfram.com&sz=32)mathworld.wolfram.com+2

### **F14. Cloitre’s neighbouring conjecture, A058383**

****Bibliographic record:**** OEIS A058383, comment contributed by Benoit Cloitre, 2 March 2018.

****Stable URL:**** [OEIS A058383](https://oeis.org/A058383)

****Location:**** COMMENTS.

****Quotation:****

> Conjecture: these are the only solutions >=7 to the equation A000010(x) + A000010(x-1) = floor((4*x-3)/3).

****Search rows:**** S12, S15.

****Status:**** `read in full text`.

****Relation:**** Related only.

****First public date of the comment:**** 2 March 2018.

This is evidence that Cloitre was investigating other equality conditions involving adjacent totients on the same day. The right-hand side is different, however, and this entry is not an alternative formulation of A092506.

I did not investigate the truth of this neighbouring conjecture. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

### **F15. Totient-superabundant numbers — misleading numerical fingerprint**

****Bibliographic records:**** OEIS A286268, totient-superabundant numbers; OEIS A092693, sum of iterated totients.

****Stable URLs:**** [A286268](https://oeis.org/A286268) · [A092693](https://oeis.org/A092693)

****Location:**** A286268 definition and comments; A092693 definition.

****Quotation:****

> The first 6 terms of A092506 (primes of the form 2^n + 1) are in this sequence.

****Search row:**** S14.

****Status:**** `read in full text`.

****Relation:**** Related only; not an equivalent sequence.

****Public date:**** A286268 was already present in 2017, as shown by its dated comments. The precise initial public date was not established here.

This finding is worth recording because a numerical-fingerprint search can suggest a connection that disappears when the definitions are compared.

A286268 studies record values of the sum of ****iterated**** totients divided by the original argument. Its terms include

$$
1,2,3,5,11,17,83,137,257,\ldots
$$

rather than precisely A092506. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

### **F16. Luca and Stănică — equations involving consecutive totients, 2007**

****Bibliographic record:**** Florian Luca and Pantelimon Stănică, “Linear equations with the Euler totient function,” **Acta Arithmetica**, 128(2), 2007, pp. 135–147.

****Location:**** Introduction, equation (1), and Corollary 2.2.

****Quotation, mathematical form:****

$$
a_1\phi(n+1)+\cdots+a_k\phi(n+k)=0.
$$

****Search rows:**** S17, S20, S22, S27, S28.

****Status:**** `read in full text` — relevant equation and results inspected.

****Relation:**** Related only.

****First verified public date:**** 2007.

This paper belongs to the literature most closely matching the original vocabulary of the claim. Its central equations involve linear combinations of totients at consecutive arguments, but the homogeneous equation studied is not Cloitre’s inhomogeneous floor-function equation.

I did not identify a theorem there explicitly giving the sharp upper envelope requested in the claim sheet. ![](https://www.google.com/s2/favicons?domain=https://www.impan.pl&sz=32)impan.pl

### **F17. Earlier and subsequent literature on the deficit function**

Three additional bibliographical leads are material to the history.

| Work | Status | Relevance |
| --- | --- | --- |
| David M. Burton, **Elementary Number Theory**, fourth edition, McGraw-Hill, 1998, p. 222, Exercise 17(b) | `known from a citation` | Cited by F3 for an earlier primitive-root result |
| Neville Robbins, question at the Western Number Theory Conference, San Francisco, 2002 | `known from a citation` | Investigates missing positive values of the exact deficit function |
| Pieter Moree, “Artin's primitive root conjecture — a survey,” **Integers**, 12A, 2012 | `read in full text` | Reviews the deficit and the surrounding distribution literature |

****Stable URL for the survey:**** [Full text](https://math.colgate.edu/~integers/a13self/a13self.pdf)

****Location:**** Moree, p. 50, item 15, “Primitive roots compared with quadratic non-residues.”

****Quotation:****

$$
g(p):=(p-1)/2-\varphi(p-1).
$$

****Search rows:**** S30, S31, S35, S36.

****Relation:**** Historical corroboration and additional search leads.

Moree connects the function with the work of Luca and Walsh, Robbins, and Gun and collaborators. Its discussion shows that the relevant deficit is an established object within the literature on primitive roots.

The cited Robbins question from 2002 and the Burton exercise were not inspected in their original sources. They cannot be treated as independently verified original proofs. ![](https://www.google.com/s2/favicons?domain=https://math.colgate.edu&sz=32)math.colgate.edu+2

### **F18. Mathematics Stack Exchange — explicit proof in equivalent vocabulary, 2021**

****Bibliographic record:**** “Quadratic residues of Fermat primes,” question by user mahmir; answer by user Joffan, Mathematics Stack Exchange, 19 February 2021.

****Stable URL:**** [Question 4031789](https://math.stackexchange.com/questions/4031789/quadratic-residues-of-fermat-primes)

****Location:**** Answer posted at 18:17 on 19 February 2021.

****Quotation:****

> the only case when $\phi(p-1)=(p-1)/2$ will be when $p-1$ has no odd factors

****Search row:**** S44.

****Status:**** `read in full text`.

****Relation:**** A direct elementary proof of the odd-prime case under the equivalent primitive-root formulation.

****First public date:**** 19 February 2021.

This discussion postdates Cloitre’s conjecture but predates the lab's 2026 submission. It independently uses the same elementary equality argument.

I did not find any indication that the discussion was motivated by A092506 itself. ![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange

## **4. Mathematical comparison and verification**

This section is an independent deduction from the established identities, not a claim that I found the following complete proof printed verbatim in an earlier publication.

### **4.1. Classical inequalities**

For every integer $n>1$,

$$
\phi(n)\leq n-1,
$$

with equality if and only if $n$ is prime.

For every positive even integer $n$,

$$
\phi(n)\leq \frac n2,
$$

with equality if and only if $n$ is a power of two.

The second result follows immediately from Euler’s product formula:

$$
\frac{\phi(n)}n=
\frac12
\prod_{\substack{r\mid n\\r\text{ odd prime}}}
\left(1-\frac1r\right).
$$

Every additional factor is strictly smaller than 1.

These are sufficient to settle Cloitre’s conjecture without any analytic estimates, computational search, or unproved hypothesis.

### **4.2. Stronger parity-dependent upper bound**

Write

$$
S(x)=\phi(x)+\phi(x-1).
$$

For odd $x\geq3$,

$$
\begin{aligned}
S(x)
&\leq (x-1)+\frac{x-1}{2}\\
&=\frac{3(x-1)}2\\
&=\left\lfloor\frac{3x-2}{2}\right\rfloor.
\end{aligned}
$$

Equality holds if and only if both component inequalities are equalities. Equivalently,

$$
x\text{ is prime},\qquad
x-1=2^k.
$$

For even $x\geq4$,

$$
\begin{aligned}
S(x)
&\leq \frac x2+(x-2)\\
&=\frac{3x}{2}-2\\
&<\left\lfloor\frac{3x-2}{2}\right\rfloor.
\end{aligned}
$$

Finally, $x=2$ satisfies the equation because

$$
\phi(2)+\phi(1)=1+1=2.
$$

We consequently obtain the stronger piecewise upper bound

$$
\boxed{
S(x)\leq
\begin{cases}
2,&x=2,\\[2pt]
\dfrac{3(x-1)}2,&x\geq3\text{ odd},\\[5pt]
\dfrac{3x}2-2,&x\geq4\text{ even}.
\end{cases}}
$$

Its equality cases are completely characterized.

| Argument | Equality in the piecewise bound |
| --- | --- |
| $x=2$ | Always |
| Odd $x\geq3$ | Fermat primes |
| Even $x\geq4$ | Powers of two whose predecessor is a Mersenne prime |

The even-argument result follows because equality requires simultaneously that $x$ be a power of two and $x-1$ be prime.

This bound is sharp in the sense that the stated equality cases are attained. No assertion concerning infinitely many equality cases is needed.

### **4.3. Numerical comparison**

### **Consecutive totients and their extremal values**

The known Fermat-prime equality cases, the exceptional solution 2, and illustrative even arguments.![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20234%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Ctext%20x%3D%2227%22%20y%3D%2226%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E2%3C%2Ftext%3E%3Crect%20x%3D%2243%22%20y%3D%2212%22%20width%3D%22122%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%233977AD%22%2F%3E%3Crect%20x%3D%22165%22%20y%3D%2212%22%20width%3D%22122%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%2370A99C%22%2F%3E%3Cline%20x1%3D%22287%22%20y1%3D%229%22%20x2%3D%22287%22%20y2%3D%2235%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22298%22%20y%3D%2226%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E2%2F2%3C%2Ftext%3E%3Ctext%20x%3D%2227%22%20y%3D%2258%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E3%3C%2Ftext%3E%3Crect%20x%3D%2243%22%20y%3D%2244%22%20width%3D%22162.66666666666666%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%233977AD%22%2F%3E%3Crect%20x%3D%22205.66666666666666%22%20y%3D%2244%22%20width%3D%2281.33333333333333%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%2370A99C%22%2F%3E%3Cline%20x1%3D%22287%22%20y1%3D%2241%22%20x2%3D%22287%22%20y2%3D%2267%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22298%22%20y%3D%2258%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E3%2F3%3C%2Ftext%3E%3Ctext%20x%3D%2227%22%20y%3D%2290%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E5%3C%2Ftext%3E%3Crect%20x%3D%2243%22%20y%3D%2276%22%20width%3D%22162.66666666666666%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%233977AD%22%2F%3E%3Crect%20x%3D%22205.66666666666666%22%20y%3D%2276%22%20width%3D%2281.33333333333333%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%2370A99C%22%2F%3E%3Cline%20x1%3D%22287%22%20y1%3D%2273%22%20x2%3D%22287%22%20y2%3D%2299%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22298%22%20y%3D%2290%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E6%2F6%3C%2Ftext%3E%3Ctext%20x%3D%2227%22%20y%3D%22122%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E8%3C%2Ftext%3E%3Crect%20x%3D%2243%22%20y%3D%22108%22%20width%3D%2288.72727272727273%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%233977AD%22%2F%3E%3Crect%20x%3D%22131.72727272727275%22%20y%3D%22108%22%20width%3D%22133.0909090909091%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%2370A99C%22%2F%3E%3Cline%20x1%3D%22287%22%20y1%3D%22105%22%20x2%3D%22287%22%20y2%3D%22131%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22298%22%20y%3D%22122%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E10%2F11%3C%2Ftext%3E%3Ctext%20x%3D%2227%22%20y%3D%22154%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E17%3C%2Ftext%3E%3Crect%20x%3D%2243%22%20y%3D%22140%22%20width%3D%22162.66666666666666%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%233977AD%22%2F%3E%3Crect%20x%3D%22205.66666666666666%22%20y%3D%22140%22%20width%3D%2281.33333333333333%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%2370A99C%22%2F%3E%3Cline%20x1%3D%22287%22%20y1%3D%22137%22%20x2%3D%22287%22%20y2%3D%22163%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22298%22%20y%3D%22154%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E24%2F24%3C%2Ftext%3E%3Ctext%20x%3D%2227%22%20y%3D%22186%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20text-anchor%3D%22end%22%3E32%3C%2Ftext%3E%3Crect%20x%3D%2243%22%20y%3D%22172%22%20width%3D%2283.06382978723404%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%233977AD%22%2F%3E%3Crect%20x%3D%22126.06382978723404%22%20y%3D%22172%22%20width%3D%22155.74468085106383%22%20height%3D%2220%22%20rx%3D%222%22%20fill%3D%22%2370A99C%22%2F%3E%3Cline%20x1%3D%22287%22%20y1%3D%22169%22%20x2%3D%22287%22%20y2%3D%22195%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%20opacity%3D%22.8%22%2F%3E%3Ctext%20x%3D%22298%22%20y%3D%22186%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E46%2F47%3C%2Ftext%3E%3Crect%20x%3D%2243%22%20y%3D%22215%22%20width%3D%229%22%20height%3D%229%22%20rx%3D%221%22%20fill%3D%22%233977AD%22%2F%3E%3Ctext%20x%3D%2257%22%20y%3D%22223%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%CF%86(x)%3C%2Ftext%3E%3Crect%20x%3D%22104%22%20y%3D%22215%22%20width%3D%229%22%20height%3D%229%22%20rx%3D%221%22%20fill%3D%22%2370A99C%22%2F%3E%3Ctext%20x%3D%22118%22%20y%3D%22223%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E%CF%86(x%E2%88%921)%3C%2Ftext%3E%3Cline%20x1%3D%22187%22%20y1%3D%22214%22%20x2%3D%22187%22%20y2%3D%22226%22%20stroke%3D%22currentColor%22%20stroke-dasharray%3D%223%202%22%2F%3E%3Ctext%20x%3D%22195%22%20y%3D%22223%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ETarget%3C%2Ftext%3E%3C%2Fsvg%3E)Bars are normalized separately to the target in each row. Fractions display the actual sum divided by that target.

| $x$ | $\phi(x)$ | $\phi(x-1)$ | Sum | Target |
| --- | --- | --- | --- | --- |
| 2 | 1 | 1 | 2 | 2 |
| 3 | 2 | 1 | 3 | 3 |
| 5 | 4 | 2 | 6 | 6 |
| 17 | 16 | 8 | 24 | 24 |
| 257 | 256 | 128 | 384 | 384 |
| 65537 | 65536 | 32768 | 98304 | 98304 |

All six supplied numerical fingerprints agree with the theorem.

For odd primes, the equation is exactly the assertion that the established deficit function of F5–F8 vanishes.

### **4.4. The distinction between Fermat numbers and Fermat primes**

Suppose $2^k+1$ is prime and $k>0$. If $k$ has an odd divisor $d>1$, write $k=ad$. Then

$$
2^a+1\mid (2^a)^d+1,
$$

so $2^k+1$ would be composite.

Consequently, $k$ must itself be a power of two.

The exact solution set is therefore

$$
\boxed{
\{2\}\cup
\{2^{2^m}+1:
m\geq0,\ 2^{2^m}+1\text{ prime}\}.
}
$$

This does ****not**** assert that the six currently known solutions exhaust the set forever. Such an assertion would require proving that there are no further Fermat primes.

## **5. Answers**

### **Q1. Is the statement, or a stronger one, already established? Where, by whom, when?**

****Answer:**** Its mathematical substance is established. I found no independent earlier publication explicitly stating and proving the complete consecutive-totient equation with the floor on its right-hand side.

However, the nontrivial equality characterization for odd primes is already present in:

| Year | Author or authors | Established result |
| --- | --- | --- |
| 1991 | Niven, Zuckerman, Montgomery | Equivalent textbook exercise |
| 2001 | Křížek, Somer | Published proof, including explicit totient equality and strict inequality |
| 2003 | Křížek, Somer | Collection of equivalent Fermat-prime criteria |
| 2004 | Luca, Walsh | Exact arithmetic deficit and its factorization |
| 2005 | Gun et al. | Explicit positivity of the deficit for non-Fermat primes |
| 2008 | Luca, Shparlinski, Thangadurai | Explicit equivalent zero-set characterization |
| 2021 | Joffan | Elementary proof in a public mathematical discussion |
| 2026 | Cohen | Extension of the ratio characterization to odd prime powers |

The whole claim follows by applying classical bounds to the two consecutive arguments, together with the exceptional case $x=2$.

****Confidence:**** High for the mathematical relationship; medium for the absence of an earlier publication containing the literal equation.

****Findings:**** F2–F9, F13, F18.

### **Q2. Is it already in the OEIS?**

****Answer:**** Yes, in multiple senses.

The exact statement is already present as Cloitre’s 2018 conjecture in A092506. The corresponding deficit restricted to odd prime arguments is already present in A098006, created in 2004, with a relevant explicit Fermat-prime comment from 2007.

I did not identify a separately established OEIS entry containing the entire unrestricted consecutive-totient equality as a proved characterization.

The pending draft reported in the claim sheet was not independently accessible and was excluded as prior art in any case.

****Confidence:**** High for the published conjecture and related deficit sequence; low for exhaustive historical and pending-draft coverage.

****Findings:**** F1, F6, F10, F14.

### **Q3. Is the claim contradicted anywhere?**

****Answer:**** No contradiction was found. Moreover, the elementary mathematical proof rules out a genuine counterexample for the stated domain.

The apparent additional value $q=9$ in the 2026 finite-field literature is caused by a different definition and domain. It does not satisfy Cloitre’s equation.

Likewise, alternative sequences containing additional terms alongside Fermat primes were found to study different functions.

****Confidence:**** High for mathematical correctness; medium for the absence of erroneous published assertions about the equation.

****Findings:**** F3, F5, F7–F9, F15, and Section 4.

### **Q4. Is the object known under another name or in another field?**

****Answer:**** Yes. This was the most important result of the search.

The odd-prime restriction of Cloitre’s equation is the zero set of the number of quadratic nonresidues that are not primitive roots:

$$
\#\bigl(QNR(p)\setminus PR(p)\bigr).
$$

The connections are:

****Cloitre's equation****

$\phi(x)+\phi(x-1)=\lfloor(3x-2)/2\rfloor$

Classical totient bounds force

$x=2$ or $x$ an odd prime.

$x=2$

Exceptional solution

$x=p$ odd prime

$\phi(p-1)=(p-1)/2$

Zero QNRNP deficit

A098006; 2004 literature

****Fermat primes****

1991 exercise; 2001 proof

Repeating Q1–Q3 in this vocabulary gives affirmative evidence of earlier established results, an existing OEIS representation, and no mathematical contradiction.

The relevant neighbouring fields are elementary group theory, primitive-root theory, quadratic residues and finite-field arithmetic.

****Confidence:**** High.

****Findings:**** F2–F10, F17, F18.

### **Q5. Is someone working on it now?**

****Answer:**** I did not identify an independent research project specifically addressing Cloitre’s floor-totient equation during the period 29 November 2024 to 29 November 2026.

I did identify current research on the equivalent underlying ratio and the associated non-square, non-primitive elements.

Stephen D. Cohen's preprint of 23 April 2026, arXiv:2604.21429, explicitly states the Fermat-prime equality characterization and investigates further distribution questions over finite fields.

This is recent independent work in the neighbouring problem, but not evidence of a competing project to prove A092506.

Search results reproducing Athanor’s own 2026 work were excluded, including identifiable third-party mirrors.

****Confidence:**** Medium for the identified related research; low to medium for the absence of other current projects.

****Findings:**** F9; search rows S24–S25, S38–S39, S49–S52.

## **6. Verdict**

Prior-art classification

# **follows**

Mathematical confidence

****High****

Bibliographical completeness

****Partial****

Earliest verified equivalent statement: 1991.

Earliest verified published proof of the equivalent prime characterization: 2001.

Related OEIS deficit sequence: 2004.

Original floor-equation conjecture: 2018.

The verdict is **`follows`**, rather than `not-found`, because the complete conjecture is an immediate consequence of Euler’s classical totient product formula and the equality condition $\phi(n)=n-1$. In addition, the relevant odd-prime characterization was explicitly proved by Křížek and Somer in 2001 and repeatedly used in subsequent independent research. The precise floor-function formulation appears in A092506 in 2018, but I did not locate an earlier independent publication proving that formulation verbatim. Accordingly, the defensible contribution is an explicit proof of an existing OEIS conjecture and a connection to established mathematics—not a claim to have discovered a previously unknown fundamental characterization of Fermat primes.

### **Implications for the proposed OEIS submission**

The most appropriate action is an edit to A092506 rather than creation of a duplicate sequence.

For historical accuracy, I would recommend retaining Cloitre’s attribution for the formulation and acknowledging the established mathematics underlying the proof.

The particularly useful references are:

- Křížek and Somer (2001), Theorem 3.2, equations (3.2) and (3.4).
- Luca and Walsh (2004), p. 91.
- Luca, Shparlinski and Thangadurai (2008), pp. 1–2.
- OEIS A098006.

A claim of being the first published proof of the **specific floor equation** remains possible, but this search does not establish that priority conclusively.

## **7. Not covered**

The following limitations prevent this report from being certified as an exhaustive search under every requirement of the lab's `LITERATURE-SEARCH.md`.

| Source or requirement | Limitation |
| --- | --- |
| OEIS revision history | Direct history requests returned access errors. Complete edit chronology was not reconstructed. |
| Pending OEIS draft | Not independently accessible; no conclusion about its contents beyond the supplied claim sheet. |
| OEIS native numerical search | Direct whole-sequence, middle-run, shifted and difference searches were blocked. Web-indexed alternatives were used, but are not equivalent to exhaustive native lookup. |
| All OEIS cross-references | All six substantive cross-references were requested, but several returned 403 errors. Automatically generated neighbouring entries were not exhaustively examined. |
| A159611 | Identified through A098006 but not independently retrieved. |
| zbMATH Open | Native access failed. Bibliographical metadata was recovered through DML-CZ and MaRDI, not through an exhaustive native zbMATH search. |
| Google Scholar | Native search inaccessible. General full-text web indexes were used instead. |
| Citation-index completeness | OpenAlex and MaRDI records were accessible, but complete forward citation sets could not be fully inspected. |
| Citation saturation | Not achieved or certified. Further rounds could uncover additional equivalent statements. |
| Earlier textbook editions | Editions of Niven and Zuckerman predating 1991 were not compared. |
| Burton's textbook | The 1998 exercise is known from F3's citation, not independently read at its original location. |
| Robbins's conference question | The 2002 conference contribution is known from Luca and Walsh's report, not from original conference proceedings. |
| Robbins's later publications | Citation metadata was located, but the complete relevant original text was not inspected. |
| SeqFan | Web-indexed archive searches were performed; a comprehensive archive-wide search was not completed. |
| Erdős Problems | Native domain access was blocked. |
| GitHub | Publicly indexed results were examined, but native code search was restricted. |
| Zenodo | Web-indexed searches were performed; native comprehensive search was unavailable. |
| Languages | English was searched extensively; French, German and Russian received limited searches. Hungarian, Czech, Polish, Chinese, Japanese and other-language mathematical literature were not systematically searched. |
| Historical primary sources | Euler's original publications, Gauss's original text and historical number-theory compilations were not exhaustively examined. |
| Recent talks and unpublished work | No systematic search of every seminar, conference programme, private repository or unpublished manuscript was possible. |
| Search record counts | The interface did not expose dependable hit totals for all queries. Unrecorded counts have not been fabricated. |

No correspondence was sent, no account was registered, no login was performed, and no external content was modified.

****Final assessment:**** The claim sheet contains a correct and useful OEIS characterization. Independent literature establishes its underlying arithmetic substantially before 2018. The strongest evidence is the 2001 paper of Křížek and Somer, supported by the 1991 textbook exercise, the 2004 deficit-function literature, and the already existing OEIS A098006. The remaining uncertainty is one of bibliographical priority for the exact formulation, not mathematical validity.
