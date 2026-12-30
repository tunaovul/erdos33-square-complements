# Lower bounds for additive complements of the squares

Version 2, 30 December 2026. Not peer reviewed. **No human expert has read these proofs.** Comments and corrections are welcome.

An earlier version of this note, with the exponents 11/14 and 2/7 in Theorems 1 and 2, was published on 30 December 2026.

## The question

Call a set $A$ of nonnegative integers an additive complement of the squares if every nonnegative integer can be written as $a + n^2$ with $a \in A$ and an integer $n \ge 0$. Such a set must contain at least about $\sqrt N$ elements up to $N$, since each element covers at most $\sqrt N + 1$ integers there. [Erdős problem 33](https://www.erdosproblems.com/33) asks for the smallest possible value of

$$L(A) = \limsup_{N\to\infty} \frac{|A\cap[1,N]|}{\sqrt N}.$$

The bound $L(A) \ge 4/\pi$ is known (it is attributed to Cilleruelo and to Habsieger), and constructions give upper bounds. The exact value is open.

## The results

Write $A(N) = |A \cap [1,N]|$, and let $E(N)$ be the number of representations $k = a + n^2$ ($a \in A$, $n \ge 0$ an integer) with $k \le N$, beyond the first one for each $k$. Let $e(A) = \limsup E(N)/N$. In Theorems 1 and 2 the constants $d, d' > 0$ and the thresholds are absolute.

- **Theorem 1.** Every additive complement of the squares has $E(N) \ge d\,N^{19/24}$ for all large $N$.
- **Theorem 2.** Every additive complement of the squares has $A(N) \ge (4/\pi)\sqrt N + d'\,N^{7/24}$ for all large integers $N$.
- **Theorem 3.** For all $\eta, C > 0$ and every integer $l \ge 0$ there is $\epsilon > 0$ such that $L(A) \ge 4/\pi + \epsilon$ for every additive complement $A$ with the following property. At scales $T$ with $T/d$ arbitrarily large, at least $\eta T$ of the elements up to $T^2$ lie in at most $C (T/d)^{1/100}$ arithmetic progressions with a common difference $d$, each with at most $T (T/d)^{-1/100}$ terms. Here $d$ may grow with $T$, but has at most $l$ distinct prime factors. The case $d = 1$ contains the earlier version of Theorem 3 (concentration in few short intervals).
- **Theorem 4.** For every $0 < \eta \le 1$ there are positive constants $D_\eta, K_\eta, \alpha_\eta$ and a threshold, all depending only on $\eta$, with the following property. If $A$ is an additive complement of the squares and, at an integer scale $T$ above the threshold, at least $\eta T$ of the elements of $A$ up to $T^2$ lie in one residue class modulo some $d \ge D_\eta$, then $E(K_\eta T^2) \ge \alpha_\eta T^2$. There is no condition on $d$ beyond its size. If this happens at arbitrarily large scales, then $L(A) \ge (4/\pi)(1 + \alpha_\eta/K_\eta)$.
- **Proposition 1.** $L(A) \ge (4/\pi)(1 + e(A))$ for every additive complement. Conversely, $L(A) > 4/\pi$ forces $e(A) > 0$, with an explicit bound. So a uniform gap above $4/\pi$ holds if and only if $e(A)$ is bounded below by an absolute positive constant.

The proofs are in [PROOF.md](PROOF.md). The key step of Theorem 1 is a projection estimate. For a set $G$ of pairs $(y, q)$ in which $q$ determines $y$, if the maps $y + j^2 q$ for fourteen explicit rationals $j$ each take at most $D$ values on $G$, then $|G| \le \sqrt 6\, D^{12/7}$. Its proof pairs points of $G$ with a common value of $y + 9q$, groups the resulting triples $(x, q, q')$ by the value of $z = x - 9q + 16q'$, and applies, inside each such fibre, an estimate with exponent $7/4$ for six slopes built from Pythagorean triples. Theorem 2 follows from Theorem 1 by a weighted count. Theorem 3 uses a bounded test built from smooth windows on a range of outputs, taken separately in each residue class modulo $d$, and oscillatory integral estimates for the smooth windows. Theorem 4 uses a quadratic character for a large prime factor of $d$, a pigeonhole argument for large $d$, and a count modulo a square for $d$ with only small prime factors.

## What this does and does not say

- Theorem 2 improves the classical bound by a power of $N$ at **every** large $N$, for every complement. Divided by $\sqrt N$ the improvement tends to zero, so it does not change the constant $4/\pi$ for the limsup.
- By Proposition 1, a uniform gap $L(A) \ge 4/\pi + \epsilon$ for all complements is equivalent to $E(N) \ge \alpha N$ at arbitrarily large $N$, with $\alpha > 0$ absolute, for every complement. Theorem 1 gives growth $N^{19/24}$ only. So the question of a uniform gap, and the value of the infimum, stay open.
- Theorems 3 and 4 give a uniform gap only for complements with the stated concentration, at arbitrarily large scales. Theorem 3 now covers the block example of the earlier version, which fails the interval condition but has concentration in progressions with growing step (Section 6 of [PROOF.md](PROOF.md)). We do not know whether every complement with limsup close to $4/\pi$ has such concentration. Section 6 also shows that the limiting profile of the counting function alone does not force it.

## Relation to earlier work

Theorems 1 and 2 improve the exponents $11/14$ and $2/7$ of our earlier version of this note. Theorem 3 extends its interval condition to progressions with growing step. Theorem 4 and the converse half of Proposition 1 are new in this version.

These comparisons come from two literature searches made on 30 December 2026: arXiv (including the version history of the closest paper and the papers citing it), the problem page and its forum thread, the erdosproblems database, Zenodo and GitHub. Google Scholar could not be searched directly.

- For the excess $E(N)$, Chen and Fang (J. Number Theory 180, 2017) proved $E(N) \gg N^{1/4}\log N$, and Ding, Sun, Wang and Xia (Discrete Math. 349, 2026, article 114763) proved $E(N) \gg N^{1/2}$.
- Ding, Krause, Sándor, Sun and Zhang, [arXiv:2512.15407](https://arxiv.org/abs/2512.15407) (version 6, July 2026), prove a lower bound of order $N^{3/4}/\sqrt{T(N)}$ for the excess, where $T(N)$ is the largest number of divisors of an integer up to $N$. That is an exponent $3/4 - o(1)$. We have not compared their conventions with ours in detail. Version 1 of that paper claimed linear excess for infinitely many $N$, and version 3 claimed linear excess for all large $N$ with an absolute constant, together with a uniform gap above $4/\pi$. Version 4 replaced the excess bound by a weaker one and dropped the uniform gap.
- For the counting function, a result of Ding (C. R. Math. 358, 2020) gives $A(N) - (4/\pi)\sqrt N \ge c > 0$ for infinitely many $N$. Theorem 2 gives a power of $N$, at all large $N$.
- An exponent $7/4$ in a projection estimate of this kind appears in work of Katz and Tao on arithmetic projections ([arXiv:math/9906097](https://arxiv.org/abs/math/9906097)). We found no source that applies such an estimate to this problem.

The searches were made for the earlier version, with the exponents $11/14$ and $2/7$. They found those bounds in none of the current versions of these sources, and no unconditional improvement of the constant $4/\pi$. Theorems 1 and 2 imply those bounds, so the same holds for them. (The withdrawn version 3 above would have implied Theorem 1.) The searches did not look specifically for results like Theorems 3 and 4. None of this excludes that the results appear elsewhere.

## How this was found and checked

The arguments were found by GPT-6.3 Astra (OpenAI), working in a research setup for Erdős problems that I run. The earlier version was refereed by a separate session of Claude Opus (Anthropic). This version comes from a second round by the same AI model, GPT-6.3 Astra. A fresh session of Claude Opus 5.5 (Anthropic), which had not seen this round before, refereed it and found all four of its claims correct: the projection exponent $12/7$ with Theorems 1 and 2, the uniform gap of Theorem 3, the residue result of Theorem 4, and the comparison of Proposition 1. It reported no failing step and no gap.

The referee checked the identities of the projection estimates in exact rational arithmetic, and tested the determination steps numerically on random examples, with controls that must fail. The inequality of Lemma 2 itself was checked by hand. The referee also ran it on small random graphs, but there the images are about as large as the graph, so these tests exercise it only weakly. It could not be stress-tested where the images are much smaller than the graph. The referee checked the arithmetic, the exponents, the constants and the quantifiers of Theorems 1, 2 and 4 and of Proposition 1, and brute-forced the counting facts on square roots modulo $d$ used in Theorem 3. It checked the oscillatory estimates of Section 4.1 for structure, exponents and uniformity, but not constant by constant. We have no Lean proof of these results.

A SHA-256 hash of the refereed draft of the earlier version (beginning `14710c40`) was published on 30 December 2026 in [this list](https://github.com/tunaovul/erdos64-large-girth/blob/main/PRIORITY_STAMPS.md).

## License

Apache-2.0 (`LICENSE`).
