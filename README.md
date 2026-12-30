# Lower bounds for additive complements of the squares

30 December 2026. Not peer reviewed. **No human expert has read these proofs.** Comments and corrections are welcome.

## The question

Call a set $A$ of nonnegative integers an additive complement of the squares if every nonnegative integer can be written as $a + n^2$ with $a \in A$ and an integer $n \ge 0$. Such a set must contain at least about $\sqrt N$ elements up to $N$, since each element covers at most $\sqrt N + 1$ integers there. [Erdős problem 33](https://www.erdosproblems.com/33) asks for the smallest possible value of

$$L(A) = \limsup_{N\to\infty} \frac{|A\cap[1,N]|}{\sqrt N}.$$

The bound $L(A) \ge 4/\pi$ is known (it is attributed to Cilleruelo and to Habsieger), and constructions give upper bounds. The exact value is open.

## The results

Write $A(N) = |A \cap [1,N]|$, and let $E(N)$ be the number of representations $k = a + n^2$ ($a \in A$, $n \ge 0$ an integer) with $k \le N$, beyond the first one for each $k$. In Theorems 1 and 2 the constants $d, d' > 0$ and the thresholds are absolute.

- **Theorem 1.** Every additive complement of the squares has $E(N) \ge d\,N^{11/14}$ for all large $N$.
- **Theorem 2.** Every additive complement of the squares has $A(N) \ge (4/\pi)\sqrt N + d'\,N^{2/7}$ for all large integers $N$.
- **Theorem 3.** For all $\eta, C > 0$ there is $\epsilon > 0$ such that $L(A) \ge 4/\pi + \epsilon$ for every additive complement $A$ in which, at arbitrarily large scales $T$, at least $\eta T$ of the elements up to $T^2$ lie in at most $C T^{1/100}$ intervals of length $T^{99/100}$.

The proofs are in [PROOF.md](PROOF.md). The key step of Theorem 1 is a projection estimate: for a set $G$ of pairs $(x, q)$ in which $q$ determines $x$, if the four maps $x + (j^2 - 169)q$, $j = 1, 2, 13, 97$, each take at most $D$ values on $G$, then $|G| \le D^{7/4}$. It uses the identity $-1/165 + 1/9240 = -1/168$. Theorem 2 follows from Theorem 1 by a weighted count. Theorem 3 uses a bounded test built from smooth windows on a range of outputs, and oscillatory integral estimates for the smooth windows.

## What this does and does not say

- Theorem 2 improves the classical bound by a power of $N$ at **every** large $N$, for every complement. Divided by $\sqrt N$ the improvement tends to zero, so it does not change the constant $4/\pi$ for the limsup.
- A uniform gap $L(A) \ge 4/\pi + \epsilon$ for all complements would follow from $E(N) \ge \alpha N$ at arbitrarily large $N$, with $\alpha > 0$ absolute, because $L(A) \ge (4/\pi)(1 + e(A))$ with $e(A) = \limsup E(N)/N$. Theorem 1 gives growth $N^{11/14}$ only. So the question of a uniform gap, and the value of the infimum, stay open.
- Theorem 3 gives a uniform gap only for complements that put at least $\eta T$ of their elements up to $T^2$ into few short intervals, at arbitrarily large scales $T$. Complements with finite limsup need not do so (an example is in Section 5 of [PROOF.md](PROOF.md)).

## Relation to earlier work

These comparisons come from two literature searches made on 30 December 2026: arXiv (including the version history of the closest paper and the papers citing it), the problem page and its forum thread, the erdosproblems database, Zenodo and GitHub. Google Scholar could not be searched directly.

- For the excess $E(N)$, Chen and Fang (J. Number Theory 180, 2017) proved $E(N) \gg N^{1/4}\log N$, and Ding, Sun, Wang and Xia (Discrete Math. 349, 2026, article 114763) proved $E(N) \gg N^{1/2}$.
- Ding, Krause, Sándor, Sun and Zhang, [arXiv:2512.15407](https://arxiv.org/abs/2512.15407) (version 6, July 2026), prove a lower bound of order $N^{3/4}/\sqrt{T(N)}$ for the excess, where $T(N)$ is the largest number of divisors of an integer up to $N$. That is an exponent $3/4 - o(1)$. We have not compared their conventions with ours in detail. Version 1 of that paper claimed linear excess for infinitely many $N$, and version 3 claimed linear excess for all large $N$ with an absolute constant, together with a uniform gap above $4/\pi$. Version 4 replaced the excess bound by a weaker one and dropped the uniform gap.
- For the counting function, a result of Ding (C. R. Math. 358, 2020) gives $A(N) - (4/\pi)\sqrt N \ge c > 0$ for infinitely many $N$. Theorem 2 gives a power of $N$, at all large $N$.
- An exponent $7/4$ in a projection estimate of this kind appears in work of Katz and Tao on arithmetic projections ([arXiv:math/9906097](https://arxiv.org/abs/math/9906097)). We found no source that applies such an estimate to this problem.

We found Theorems 1 and 2 in none of the current versions of these sources, and no unconditional improvement of the constant $4/\pi$. (The withdrawn version 3 above would have implied Theorem 1.) The searches did not look specifically for results like Theorem 3. None of this excludes that the results appear elsewhere.

## How this was found and checked

The arguments were found by GPT-6.3 Astra (OpenAI), working in a research setup for Erdős problems that I run. A separate session of Claude Opus (Anthropic), which had not seen the work before, refereed the draft. It found the three theorems correct and one side inequality wrong. That inequality is not used and is not in this version. The referee checked the arithmetic, the exponents and the quantifiers of the three statements, and ran numerical checks of the identities, the projection estimate on random examples and inequality (P) on explicit covers. It checked the oscillatory estimates of Section 4.1 for structure, exponents and uniformity, but not constant by constant. We have no Lean proof of these results.

A SHA-256 hash of the refereed draft (beginning `14710c40`) was published on 30 December 2026 in [this list](https://github.com/tunaovul/erdos64-large-girth/blob/main/PRIORITY_STAMPS.md).

## License

Apache-2.0 (`LICENSE`).
