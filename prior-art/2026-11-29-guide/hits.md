# Records listed by each query: A092506: phi(x)+phi(x-1) = floor((3x-2)/2) iff x = 2 or a Fermat prime

### 1. OEIS: `phi(n)+phi(n-1)`

https://oeis.org/search?q=phi%28n%29%2Bphi%28n-1%29&fmt=json

- A092404 | 2004 |  | a(n) = phi(n) + phi(n+1). | 
- A066813 | 2003 |  | a(n) = lcm(phi(n), phi(n+1)). | 
- A132794 | 2007 |  | Numbers n such that sigma(phi(n)) -phi(n) -1 = phi(sigma(n) -n -1). | 
- A161963 | 2010 |  | Even numbers n for which phi(n) > phi(n+1). | 
- A220160 | 2012 |  | Numbers n for which phi(n) = phi(n-1) - phi(n+1). | 
- A099079 | 2005 |  | Numbers n such that phi(n).phi(n-1). ... .phi(2).phi(1) is prime (dots between numbers mean concatenation). | 
- A066167 | 2003 |  | Numbers n such that phi(n) = (phi(n+1) + phi(n-1))/2. | 
- A062789 | 2003 |  | a(n) = gcd(n, phi(n) * (phi(n) + 1)). | 
- A067798 | 2003 |  | Numbers n such that phi(n)+phi(n+1)=n+1. | 
- A074770 | 2003 |  | Numbers n such that tau(n) > tau(n+1), phi(n) > phi(n+1) and sigma(n) > sigma(n+1). | 

### 2. OEIS: `phi(n) + phi(n+1) Fermat primes`

https://oeis.org/search?q=phi%28n%29%20%2B%20phi%28n%2B1%29%20Fermat%20primes&fmt=json

- A067319 | 2003 |  | Numbers n such that phi(n)^phi(n)+1 is prime. | 
- A245529 | 2014 |  | Numbers n such that 12^phi(n) == 1 (mod n^2), where phi(n) is Euler's totient function. | 
- A066727 | 2003 |  | Least factor of n^phi(n) - 1. | 
- A003277 | 1991 |  | Cyclic numbers: k such that k and phi(k) are relatively prime; also k such that there is just one group of order k, i.e., A000001(k) = 1. | 
- A256510 | 2015 |  | Primes p such that phi(p-2) = phi(p-1). | 
- A000225 | 1991 |  | a(n) = 2^n - 1. (Sometimes called Mersenne numbers, although that name is usually reserved for A001348.) | 
- A015775 | 1999 |  | Numbers j such that (phi(j) + 1) | sigma(j + 1), where phi is Euler's totient function A000010. | 
- A256439 | 2015 |  | Numbers k such that phi(k-1)+1 divides sigma(k). | 
- A197658 | 2013 |  | Smallest k such that i^k = i mod n for each i in [0..n-1], or 0 if no such k exists. | 
- A239363 | 2014 |  | Numbers k such that phi(k+1) - phi(k) = k/2. | 

### 3. zbMATH Open: `totient & consecutive & integers & "Fermat primes"`

https://api.zbmath.org/v1/document/_search?search_string=totient%20%26%20consecutive%20%26%20integers%20%26%20%22Fermat%20primes%22&results_per_page=25


### 4. zbMATH Open: `"Euler function" & consecutive & sum & inequality`

https://api.zbmath.org/v1/document/_search?search_string=%22Euler%20function%22%20%26%20consecutive%20%26%20sum%20%26%20inequality&results_per_page=25

- Zbl 1342.11079 | 2016 | Bayless, Jonathan, Kinlaw, Paul | Consecutive coincidences of Euler's function | Int. J. Number Theory 12, No. 4, 1011-1026 (2016).
- Zbl 0185.10503 | 1969 | Norton, K. K. | On the distribution of k-th power residues and non-residues modulo n | J. Number Theory 1, 398-418 (1969).

### 5. arXiv (all years): `all:totient AND all:consecutive AND all:"Fermat primes"`

http://export.arxiv.org/api/query?search_query=all%3Atotient%20AND%20all%3Aconsecutive%20AND%20all%3A%22Fermat%20primes%22&start=0&max_results=25&sortBy=relevance


### 6. arXiv (all years): `all:"Euler's totient" AND all:"consecutive integers" AND all:sum`

http://export.arxiv.org/api/query?search_query=all%3A%22Euler%27s%20totient%22%20AND%20all%3A%22consecutive%20integers%22%20AND%20all%3Asum&start=0&max_results=25&sortBy=relevance


### 7. arXiv (last 24 months): `all:totient AND all:"Fermat prime"`

http://export.arxiv.org/api/query?search_query=%28all%3Atotient%20AND%20all%3A%22Fermat%20prime%22%29%20AND%20submittedDate%3A%5B202411280000%20TO%20202611292359%5D&start=0&max_results=25&sortBy=submittedDate&sortOrder=descending

- arXiv:2508.05698v3 | 2025-08-06 | Xiang Li, Allison Pacelli | Iteration Sums of The Euler Totient Function Regarding Powers of Fermat Primes | 

### 8. OpenAlex (full text): `Euler totient phi(n)+phi(n-1) upper bound 3n/2 equality Fermat primes`

https://api.openalex.org/works?search=Euler%20totient%20phi%28n%29%2Bphi%28n-1%29%20upper%20bound%203n%2F2%20equality%20Fermat%20primes&per-page=25

- https://openalex.org/W4327675360 | 2020 | Hubert Schaetzel | Hilbert's tenth problem. Asymptotic Diophantine enumerations. Hypervolumes method | cited by 0
- doi:10.15760/pdxopen-37 | 2022 | J. J. P. Veerman | An Introduction to Number Theory | cited by 1

### 9. Crossref: `sum of Euler totient at consecutive integers bound`

https://api.crossref.org/works?query.bibliographic=sum%20of%20Euler%20totient%20at%20consecutive%20integers%20bound&rows=20&select=DOI,title,author,issued,container-title

- doi:10.1016/j.indag.2019.01.009 | 2019 | Wu | On a sum involving the Euler totient function | Indagationes Mathematicae
- doi:10.3390/math7111083 | 2019 | Kim, Sarp, Ikikardes | Iterating the Sum of Möbius Divisor Function and Euler Totient Function | Mathematics
- doi:10.1016/j.jnt.2015.11.012 | 2016 | Curtin, Pourgholi | An Euler totient sum inequality | Journal of Number Theory
- doi:10.54870/1551-3440.1167 | 2009 | Humble | SUM OF "N" CONSECUTIVE INTEGERS | The Mathematics Enthusiast
- doi:10.2307/2690997 | 1994 | Chilaka | Proof without Words: Sum of Products of Consecutive Integers | Mathematics Magazine
- doi:10.70729/j2013455 | 2015 | Sangeetha, Maheswari | Edge Domination in Euler Totient Cayley Graph | International Journal of Scientific Engineering and Research
- doi:10.4064/cm130-1-11 | 2013 | Broughan, Ford, Luca | On square values of the product of the Euler totient and sum of divisors functions | Colloquium Mathematicum
- doi:10.1080/0025570x.1994.11996251 | 1994 | Chilaka | Proof without Words Sum of Products of Consecutive Integers | Mathematics Magazine
- doi:10.2307/2003250 | 1967 | Cohen | On the Sum of the Squares of Two Consecutive Integers | Mathematics of Computation
- doi:10.1080/0025570x.1964.11975472 | 1964 | Alfred | Consecutive Integers Whose Sum of Squares is a Perfect Square | Mathematics Magazine
- doi:10.4153/cjm-1950-036-3 | 1950 | Leveque | On Representations as a Sum of Consecutive Integers | Canadian Journal of Mathematics
- doi:10.17654/0973563122001 | 2022 | Kobayashi | PROOF WITHOUT WORDS: RELATIONSHIP BETWEEN THE SUM OF NATURAL NUMBERS AND THE SUM OF THE PRODUCT OF TWO CONSECUTIVE INTEGERS | Far East Journal of Mathematical Education
- doi:10.1090/s0025-5718-1967-0222010-9 | 1967 | Cohen | On the sum of the squares of two consecutive integers | Mathematics of Computation
- doi:10.17654/0973563123007 | 2023 | Kobayashi | PROOF WITHOUT WORDS: THE SUM OF THE PRODUCT OF TWO CONSECUTIVE INTEGERS | Far East Journal of Mathematical Education
- doi:10.1080/0025570x.1964.11975520 | 1964 | Philipp | Note on Consecutive Integers Whose Sum of Squares is a Perfect Square | Mathematics Magazine
- doi:10.1080/0025570x.2025.2453393 | 2025 | Chakraborty, Mortini | Sum of Squares of Consecutive Integers: A Proof Using Complex Analysis | Mathematics Magazine
- doi:10.20944/preprints202510.1850.v1 | 2025 | Cody | Withdrawn: The Euler Totient Divisibility Problem a Complete Classification | 
- doi:10.1515/integers-2011-0125 | 2012 | Chen | A Probabilistic Look at Series Involving Euler's Totient Function | Integers
- doi:10.21275/mr251106205742 | 2025 | B | Proofs of the Infinitude of Prime Numbers Using the Euler Totient Function and the Mobius Function | International Journal of Science and Research (IJSR)
- doi:10.20944/preprints201802.0119.v1 | 2018 | Duran, Acikgoz | Some Computations between Sums of Powers of Consecutive Integers and Alternating Sums of Powers of Consecutive Integers | 

### 10. Mathematics Stack Exchange: `phi(n)+phi(n-1) 3n/2`

https://api.stackexchange.com/2.3/search/excerpts?order=desc&sort=relevance&q=phi%28n%29%2Bphi%28n-1%29%203n%2F2&site=math&pagesize=20

- https://math.stackexchange.com/q/3296707 | 2019-07-18 |  | Questions on a proof to show if $\Phi(n)=\sum^n_{i=1}\phi(i)$, where $\phi$ is the Euler phi function then $\Phi(n)=\tfrac{3n^2}{\pi}+O(n\log(n))$ | question
- https://math.stackexchange.com/q/2728245 | 2018-04-08 |  | Let $\phi$ be Euler's totient function. Prove that $\phi(3n) = 3\phi(n)$ iff 3 divides n. | question
- https://math.stackexchange.com/q/4151824 | 2021-05-26 |  | Average order of $\phi(n)$ | question
- https://math.stackexchange.com/q/1637751 | 2016-02-02 |  | The application $\phi : \mathbb{Z} \to \mathbb{Z} /5\mathbb{Z}$, defined as $\phi(n)= 3n$, is a ring homomorphism | question
- https://math.stackexchange.com/q/5047374 | 2025-03-19 |  | Computing $\int_0^{\pi(1-1/N)}\mathrm{d}\phi\,\left(\frac{\sin^N(\phi+\pi/N) -\sin^N(\phi)}{\sin^N(\phi+\pi/N) +\sin^N(\phi)}\right)^2$ | question
- https://math.stackexchange.com/q/2045226 | 2016-12-05 |  | Find all $n\in \mathbb{Z^+}, \ \phi (3n)=\phi (4n)=\phi (6n)$ | question
- https://math.stackexchange.com/q/835927 | 2014-06-16 |  | Generalizations of $\sum_{m=3n+2}^{\infty}\phi^m=\phi^{3n}$ and $\sum_{m=13n+1}^{\infty}(\sqrt2-1)^m=\dfrac{(\sqrt2-1)^{13n}}{\sqrt2}$ | question
- https://math.stackexchange.com/q/4082196 | 2021-03-29 |  | Proving $\phi$ is not a homomorphism | answer
- https://math.stackexchange.com/q/2268588 | 2017-05-06 |  | How to know an subsequence of some sequence | question
- https://math.stackexchange.com/q/3284975 | 2019-07-06 |  | Minimize $\frac{\int_0^1 f(x)\phi''(x)\phi''(x)\,\text{d}x} {\int_0^1 g(x) \phi'(x)\phi'(x)\,\text{d}x}$ | question
- https://math.stackexchange.com/q/233414 | 2012-11-09 |  | Prove that for every integer $n$ that is not a multiple of $3$ we have $3 | (4n^{12}+3n^6+2)$ | question
- https://math.stackexchange.com/q/2894653 | 2018-08-26 |  | Number of $n$-element subsets of $\{1, 2, \dotsc, 3n\}$ with sum divisible by $n$ | question
- https://math.stackexchange.com/q/1710951 | 2016-03-23 |  | Is the following inequality involving the sum-of-divisors and Euler totient functions true? | question
- https://math.stackexchange.com/q/5120638 | 2026-01-20 |  | Why does $\Phi(u)$ not appear symmetric under $u → −u$ in Titchmarsh's $\xi$ function formula | question
- https://math.stackexchange.com/q/2621844 | 2018-01-26 |  | Image of $\mathbb{N}\setminus\{n\}$ under the map $T$ | question
- https://math.stackexchange.com/q/2957522 | 2018-10-16 |  | Mobius function and Euler Product Triangle | question
- https://math.stackexchange.com/q/416909 | 2013-06-10 |  | Have I correctly derived an inverse to the Binet formula? | question
- https://math.stackexchange.com/q/4808514 | 2023-11-16 |  | Algebraic forms for nth Roots of unity | question
- https://math.stackexchange.com/q/1077438 | 2014-12-22 |  | Integral Asymptotics for inhomogenous phase | question
- https://math.stackexchange.com/q/2332435 | 2017-06-22 |  | What percentage of proper fractions using n digits or less are in their simplest form? | answer

### 11. Mathematics Stack Exchange: `totient consecutive integers sum Fermat prime`

https://api.stackexchange.com/2.3/search/excerpts?order=desc&sort=relevance&q=totient%20consecutive%20integers%20sum%20Fermat%20prime&site=math&pagesize=20


### 12. MathOverflow: `phi(n)+phi(n+1) bound`

https://api.stackexchange.com/2.3/search/excerpts?order=desc&sort=relevance&q=phi%28n%29%2Bphi%28n%2B1%29%20bound&site=mathoverflow&pagesize=20

- https://mathoverflow.net/q/251134 | 2016-09-30 |  | A better estimate on the summatory function of $\Big( \frac{n}{\phi(n)} \Big)^a$ | question
- https://mathoverflow.net/q/98884 | 2012-06-05 |  | sum of $1/ \phi(n)^2$ | question
- https://mathoverflow.net/q/223776 | 2015-11-16 |  | How to get a good upper bound on $\sum_{1 \lt d, d|n} \phi(d)/\log d$? | question
- https://mathoverflow.net/q/420241 | 2022-04-12 |  | Bound error in approximating $E_x [H(f(x))]$ with random $(1/n) \sum_{i=1}^n \Phi(f(x_i)/h)$ where $H$ is Heaviside function and $\Phi$ is normal CDF | question
- https://mathoverflow.net/q/198615 | 2015-02-27 |  | Is anything like $\phi(n)>\dfrac n{e^\gamma\log\log n},\ \sigma(n)<e^\gamma n\log\log n$ known/conjectured for the generalizations of these functions? | question
- https://mathoverflow.net/q/405529 | 2021-10-05 |  | Are there finitely many primes $x$ such that for a fixed odd prime $p$, $n=x^{p-1}+x^{p-2}+\dotsb + x+1$ is composite and $x \mid \phi(n)$? | question
- https://mathoverflow.net/q/221357 | 2015-10-20 |  | Cyclotomic polynomials: $\Phi_n(p)$ is like $p^{\phi(n)}$ for big enough $p$, right? | question
- https://mathoverflow.net/q/252846 | 2016-10-23 |  | Bounds for relative totient function for small values | question
- https://mathoverflow.net/q/455721 | 2023-10-02 |  | The growth rate of the group $\mathbb{Z}[1/2] \rtimes _\phi \mathbb{Z}$, where $\phi (1)$ corresponds to multiplying every number by $2$ | question
- https://mathoverflow.net/q/375774 | 2020-11-06 |  | Lower bound of exponential sum | question
- https://mathoverflow.net/q/373475 | 2020-10-07 |  | A geometric approach to the odd perfect number problem? | question
- https://mathoverflow.net/q/366914 | 2020-07-30 |  | Looking for a nontrivial upper bound to the function $f(n) = \sum_{d\mid n}\phi(d)/d$ | question
- https://mathoverflow.net/q/280673 | 2017-09-08 |  | Discrete Fourier transform of the Ramanujan's sums | question
- https://mathoverflow.net/q/426756 | 2022-07-17 |  | On the sequence $a(n)=\gcd(2^n-1,\phi(2^n-1))$ | question
- https://mathoverflow.net/q/219689 | 2015-09-30 |  | Average of Short Character Sum over All Dirichlet Characters Mod n | question
- https://mathoverflow.net/q/216216 | 2015-09-02 |  | Example of measure of non-compactness | question
- https://mathoverflow.net/q/512051 | 2026-06-05 |  | Group isomorphic to $(\mathbb{Z}/n\mathbb{Z})^\times$, deducing factors of $\phi(n)$ | question
- https://mathoverflow.net/q/351681 | 2020-02-01 |  | Does $\sqrt{n}\sup_x |\Phi(\dfrac{x-\overline{X}}{S})-\Phi(x)|\to0$ in probability? | question
- https://mathoverflow.net/q/409778 | 2021-12-01 |  | Least number coprime to a given integer | question
- https://mathoverflow.net/q/491669 | 2025-04-25 |  | Is there a Carmichael number $n$ satisfying $\sigma(n)\equiv0 \pmod{n+1}$? | question

### 13. GitHub (repositories): `A092506`

https://api.github.com/search/repositories?q=A092506&per_page=10

- https://github.com/iwasborninbali/oeis-A092506 | 2026-11-12 |  | OEIS A092506: totient equation (not yet submitted) | 
