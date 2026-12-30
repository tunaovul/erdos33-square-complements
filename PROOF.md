# Lower bounds for additive complements of the squares

Version 2, 30 December 2026. Not peer reviewed. No human expert has read these proofs. See [README.md](README.md) for how they were found and checked.

## Setting

A set $A$ of nonnegative integers is an *additive complement of the squares*, or a *cover*, if every nonnegative integer $k$ can be written as $k = a + n^2$ with $a \in A$ and an integer $n \ge 0$. This is the condition of [Erdős problem 33](https://www.erdosproblems.com/33), which asks for the smallest possible value of

$$L(A) = \limsup_{N\to\infty} \frac{A(N)}{\sqrt N}, \qquad A(N) = |A \cap [1,N]| .$$

Write $c = 4/\pi$. The bound $L(A) \ge c$ is known (it is attributed to Cilleruelo and to Habsieger) and is rederived below. We use

$$B(x) = |A\cap[0,x]|, \qquad r(k) = \bigl|\lbrace (a,n) : a\in A,\ n\ge 0,\ a+n^2=k \rbrace\bigr|, \qquad E(x) = \sum_{0\le k\le x} \bigl(r(k)-1\bigr).$$

Coverage of $k=0$ gives $0 \in A$, so $B(x) = 1 + A(\lfloor x\rfloor)$, and coverage gives $r(k) \ge 1$ for all $k$. So $E(x) \ge 0$ counts the representations beyond the first one at each output, and $E$ is nondecreasing with $E(x) = E(\lfloor x \rfloor)$. Let $e(A) = \limsup_{N\to\infty} E(N)/N$. All constants below are absolute unless their dependence is shown.

## Results

**Theorem 1.** There are absolute constants $d > 0$ and $X_0$ such that every cover satisfies

$$E(X) \ \ge\ d\, X^{19/24} \qquad (X \ge X_0).$$

**Theorem 2.** There are absolute constants $d' > 0$ and $N_0$ such that every cover satisfies

$$A(N) \ \ge\ \frac{4}{\pi}\sqrt N + d'\, N^{7/24} \qquad (\text{integers } N \ge N_0).$$

**Theorem 3.** For all $\eta, C > 0$ and every integer $l \ge 0$ there is $\epsilon = \epsilon(\eta, C, l) > 0$ with the following property. Put $\delta = 1/100$. For a real $T > 0$ and a positive integer $d$ write

$$H = T/d, \qquad p = H^{-\delta}, \qquad W = pT .$$

Suppose a cover $A$ has the following property: for every $H_0$ there are a real $T$ and a positive integer $d$ with at most $l$ distinct prime factors such that $H \ge H_0$ and at least $\eta T$ elements of $A \cap [0,T^2]$ lie in a union of at most $C/p$ arithmetic progressions with common difference $d$, each with at most $W$ terms. Then $L(A) \ge c + \epsilon$.

The progressions, the scale $T$ and the step $d$ may change completely from one scale to the next. For $d = 1$ the progressions are runs of consecutive integers and $H = T$. An interval of length $T^{1-\delta} = W$ contains at most $\lfloor W\rfloor + 1 \le 2\lfloor W \rfloor$ integers when $W \ge 1$, so it splits into two runs of at most $\lfloor W \rfloor \le W$ terms. Hence the case $d = 1$ contains the earlier version of this theorem: if at arbitrarily large scales $T$ at least $\eta T$ of the elements of $A \cap [0, T^2]$ lie in at most $C T^{\delta}$ intervals of length $T^{1-\delta}$, then $L(A) \ge c + \epsilon(\eta, 2C, 0)$.

**Theorem 4.** For every $0 < \eta \le 1$ there are $D_\eta, K_\eta, \alpha_\eta > 0$, with $K_\eta$ an integer, such that the following holds for all integers $T$ above a threshold depending only on $\eta$. If $A$ is a cover, $d \ge D_\eta$ is an integer and some residue class modulo $d$ contains at least $\eta T$ elements of $A \cap [0, T^2]$, then

$$E(K_\eta T^2) \ \ge\ \alpha_\eta T^2 .$$

There is no condition on the prime factors of $d$. If a cover has this property for arbitrarily large $T$ (with $d$ and the residue class allowed to depend on $T$), then $L(A) \ge c\,(1 + \alpha_\eta/K_\eta)$. This follows from Theorem 4 and Proposition 1 below, since $E(N)/N \ge \alpha_\eta/K_\eta$ at $N = K_\eta T^2$. If the $\eta T$ elements lie in at most $m$ residue classes, one class holds at least $\eta T/m$ of them, so the same conclusion holds with $\eta/m$ in place of $\eta$.

**Proposition 1.** Every cover satisfies $L(A) \ge c\,(1 + e(A))$. If $c < L(A)$, then for every $0 < h < L(A) - c$, with $v = h/c$,

$$e(A) \ \ge\ \frac{h\sqrt v}{2(1+v)} . \tag{C}$$

If $L(A) = \infty$ then $e(A) = \infty$. Consequently, a uniform gap $L(A) \ge c + g$ for all covers, with $g > 0$ absolute, holds if and only if there is an absolute $\alpha > 0$ with $e(A) \ge \alpha$ for all covers.

Indeed, if $e(A) \ge \alpha$ for all covers, the first statement gives $L(A) \ge c + c\alpha$. If $L(A) \ge c + g$ for all covers, (C) with $h = g/2$ gives $e(A) \ge h\sqrt v / (2(1+v))$ with $v = h/c$, which is absolute.

**Remark.** Theorem 1 gives growth $N^{19/24}$ only, which is not enough for a bound $e(A) \ge \alpha$, and the correction in Theorem 2 vanishes after division by $\sqrt N$. The question of a uniform gap above $4/\pi$, and the value of the infimum, stay open.

## 1. The baseline, the comparison and the limiting profile

For $H(x) = \sum_{a \le x,\ a\in A} \sqrt{x-a}$, counting the roots $n\ge 0$ with $a + n^2 \le x$, including $n = 0$, gives

$$H(x) \ \le\ \lfloor x\rfloor + 1 + E(x) \ \le\ H(x) + B(x), \qquad H(x) = \int_0^x \frac{B(t)}{2\sqrt{x-t}}\,dt .$$

The integral of $C\sqrt t$ against this kernel is $C\pi x/4$, by the substitution $t = x\sin^2\theta$. So if $B(t) \le C\sqrt t + K$ for all $t \ge 0$, then

$$0 \ \le\ E(x) \ \le\ \Bigl(\frac{C\pi}{4} - 1\Bigr) x + (K+C)\sqrt x + K. \tag{1}$$

If $L(A) < C$, such a $K = K(A, C)$ exists. This proves $L(A) \ge c$, and it gives $e(A) \le C\pi/4 - 1$ for every $C > L(A)$, that is $L(A) \ge c\,(1 + e(A))$. The inequality is trivial when $L(A) = \infty$.

**A pointwise lower estimate.** Let $N$ be a positive integer, put $s = \sqrt N$ and give the output $k \le N$ the weight $w(k) = (N + s - k)^{-1/2}$. For an element $a \le N$ with $u = N - a$, the function $v \mapsto (u + s - v^2)^{-1/2}$ is nondecreasing on $[0, \sqrt u]$, so

$$\sum_{0 \le n \le \sqrt u} \frac{1}{\sqrt{u + s - n^2}} \ \le\ \int_0^{\sqrt u} \frac{dv}{\sqrt{u+s-v^2}} + \frac{1}{\sqrt s} \ \le\ \frac{\pi}{2} + \frac{1}{\sqrt s}.$$

Summing over the elements $a \le N$ bounds the total weight $\sum_{k \le N} r(k)\,w(k)$ from above. From below, one representation per output contributes at least $\int_0^N w = 2(\sqrt{N+s} - \sqrt s)$, since $w$ is increasing, and each of the $E(N)$ excess representations has weight at least $1/\sqrt{N+s}$, the minimum of $w$. Thus

$$\Bigl(\frac{\pi}{2} + N^{-1/4}\Bigr) B(N) \ \ge\ 2\bigl(\sqrt{N+s} - \sqrt s\bigr) + \frac{E(N)}{\sqrt{N+s}}. \tag{P}$$

Divide (P) by $\pi/2 + N^{-1/4}$. Since $2(\sqrt{N+s} - \sqrt s) = 2\sqrt N - 2N^{1/4} + O(1)$, the first term on the right becomes $c\sqrt N - O(N^{1/4})$. The factor in front of the second term is $(2/\pi)\bigl(1 + (2/\pi)N^{-1/4}\bigr)^{-1} \ge 1/\pi$ for large $N$, and that term is nonnegative. So

$$B(N) \ \ge\ c\sqrt N + \frac{1}{\pi}\,\frac{E(N)}{\sqrt{N+s}} - O(N^{1/4}) \tag{P'}$$

for all large integers $N$. Since $B(t) = B(\lfloor t\rfloor)$ and $B \ge 1$, it follows that $B(t) \ge c\sqrt t - K_1(1 + t^{1/4})$ for all real $t \ge 0$, with $K_1$ absolute.

**Proof of Proposition 1.** The first statement was proved after (1). Let $0 < h < L(A) - c$ and $v = h/c$. There are arbitrarily large $x$ with $B(x) \ge (c+h)\sqrt x$. Fix such an $x$ and put $X' = (1+v)x$. For $t \in [x, X']$, monotonicity and $\sqrt{1+v} \le 1 + v/2$ give

$$B(t) - c\sqrt t \ \ge\ (c+h)\sqrt x - c\Bigl(1 + \frac v2\Bigr)\sqrt x \ =\ \frac h2 \sqrt x .$$

Since the kernel integral of $c\sqrt t$ up to $X'$ is $X'$, the first inequality of Section 1 gives

$$E(X') \ \ge\ H(X') - X' - 1 \ =\ \int_0^{X'} \frac{B(t) - c\sqrt t}{2\sqrt{X'-t}}\,dt - 1 .$$

The part over $[x, X']$ is at least $(h/2)\sqrt x \cdot \sqrt{X' - x} = (h\sqrt v/2)\, x$. On $[0, x]$ we use $B(t) - c\sqrt t \ge -K_1(1 + t^{1/4})$, which costs at most $K_1\bigl(\sqrt{X'} + (X')^{3/4}\bigr)$. Hence

$$\frac{E(X')}{X'} \ \ge\ \frac{h\sqrt v}{2(1+v)} - O_v\bigl((X')^{-1/4}\bigr).$$

Since $E(\lfloor X' \rfloor) = E(X')$ and $\lfloor X'\rfloor \le X'$, and $X'$ is arbitrarily large, this proves (C). If $L(A) = \infty$, (C) holds for every $h > 0$, and its right side is asymptotic to $\sqrt{ch}/2$ as $h \to \infty$. So $e(A) = \infty$.

**The limiting profile.** Now suppose covers $A_i$ satisfy $L(A_i) < c + 1/i$. Choose $K_i \ge 1$ with $B_i(x) \le (c+1/i)\sqrt x + K_i$ for all $x \ge 0$, and choose scales $T = T_i \to \infty$ so large, after each cover is chosen, that $K_i/T_i \to 0$. Then for every fixed $R > 0$

$$E_i(RT^2) = o(T^2), \qquad \frac{B_i(tT^2)}{T} \ \longrightarrow\ c\sqrt t \quad \text{uniformly for } 0 \le t \le R. \tag{2}$$

The first statement is (1). For the second, the integral defining $H_i(RT^2)/T^2$ tends to $R$ by coverage and the upper bound. So the integral of the nonnegative deficit $(c+1/i)\sqrt t + K_i/T - B_i(tT^2)/T$ against $dt/(2\sqrt{R-t})$ tends to zero. This gives convergence in $L^1$, and monotonicity of $B_i$ upgrades it to uniform convergence: a deficit bounded below at a point away from zero persists on an interval of fixed length to its left, by uniform continuity of $c\sqrt t$, and near zero the upper bound suffices. In particular the number of elements of $A_i$ in any interval of scaled length $2\gamma$ inside $[0, R T^2]$, divided by $T$, is at most $c\sqrt{2\gamma} + o(1)$.

Consequently the measures $\mu_i = T^{-1}\sum_{a \in A_i} \delta_{a/T^2}$ converge on bounded intervals, against continuous functions, to $d\mu(y) = 2\,dy/(\pi\sqrt y)$. This profile satisfies

$$\int_0^t \frac{d\mu(y)}{2\sqrt{t-y}} = 1 \qquad (t > 0). \tag{3}$$

## 2. Projection estimates

All projections are over the rationals. A *graph* is a finite set $G$ of pairs $(y, q)$ of rationals in which $q$ determines $y$. For a slope $t$ write $P_t(y, q) = y + tq$.

### 2.1 Six slopes and exponent 7/4

Take the six slopes

$$s_0 = \Bigl(\frac{8}{17}\Bigr)^2,\quad s_1 = \Bigl(\frac{84}{85}\Bigr)^2,\quad s_2 = \Bigl(\frac{12}{13}\Bigr)^2,\quad s_3 = \Bigl(\frac{72}{97}\Bigr)^2,\quad s_4 = \Bigl(\frac{7}{25}\Bigr)^2,\quad s_5 = \Bigl(\frac{16}{65}\Bigr)^2 .$$

Put $\mu = s_1 - s_0 = 5456/7225$ and $\lambda = -117711/144500$. Exact fraction arithmetic gives

$$\frac{(s_2 - s_0)(s_3 - s_1)}{s_3 - s_0} \ =\ \frac{(s_4 - s_0)(s_5 - s_1)}{s_5 - s_0} \ =\ \lambda . \tag{4}$$

**Lemma 1.** If a graph $G$ has $|P_{s_i}(G)| \le D$ for $i = 0, \dots, 5$, then $|G| \le D^{7/4}$.

*Proof.* Assume $G \ne \varnothing$ and let $m = |G|$. Put $x = P_{s_0}(y, q)$. Let $V$ be the set of triples $(x, q, q')$ for which $(y, q)$ and $(y', q')$ are points of $G$ with $P_{s_0}(y,q) = P_{s_0}(y', q') = x$, allowing $q = q'$. Since $x$ takes at most $D$ values, the Cauchy–Schwarz inequality over the fibres of $x$ gives $|V| \ge m^2/D$. On a triple, the value of $P_t$ at the first point is $x + (t - s_0) q$, and at the second point it is $x + (t - s_0) q'$. Put

$$f = \bigl(x + (s_2 - s_0)q,\ x + (s_3 - s_0)q'\bigr), \qquad g = \bigl(x + (s_4 - s_0)q,\ x + (s_5 - s_0)q'\bigr),$$

so $f$ takes values in $P_{s_2}(G) \times P_{s_3}(G)$ and $g$ in $P_{s_4}(G) \times P_{s_5}(G)$. Let $\nu = x + \lambda q + \mu q'$. By (4), the weights $\lambda/(s_2 - s_0)$ and $\mu/(s_3 - s_0)$ sum to one, so the combination of the two coordinates of $f$ with these weights equals $\nu$. In the same way $g$ determines $\nu$. Together $f$ and $g$ determine the triple, since the differences of their coordinates are $(s_2 - s_4) q$ and $(s_3 - s_5) q'$.

Let $V_\nu$ be the fibre of $\nu$. On it, the value $P_{s_1}$ at the second point is $x + \mu q' = \nu - \lambda q$. It determines $q$ since $\lambda \ne 0$, then $y$ by the graph condition, then $x = y + s_0 q$, and then $q'$ from $\nu$. So $|V_\nu| \le D$. Also $|V_\nu| \le |f(V_\nu)|\,|g(V_\nu)|$. Taking the geometric mean of the two bounds and using Cauchy–Schwarz,

$$|V| \ \le\ \sqrt D \sum_\nu \bigl(|f(V_\nu)|\,|g(V_\nu)|\bigr)^{1/2} \ \le\ \sqrt D\, \Bigl(\sum_\nu |f(V_\nu)| \cdot \sum_\nu |g(V_\nu)|\Bigr)^{1/2} \ \le\ D^{5/2},$$

because the sets $f(V_\nu)$ for distinct $\nu$ are disjoint subsets of a product with at most $D^2$ elements, and so are the sets $g(V_\nu)$. Comparing with $|V| \ge m^2/D$ gives $m \le D^{7/4}$. $\square$

### 2.2 Square slopes and exponent 12/7

For each of the six slopes $s_i$ take the pair $(u_i, v_i)$ from this table.

| slope | $u$ | $v$ |
|---|---|---|
| $s_0$ | $51/10$ | $75/17$ |
| $s_1$ | $17/7$ | $13/17$ |
| $s_2$ | $13/5$ | $25/13$ |
| $s_3$ | $97/30$ | $325/97$ |
| $s_4$ | $60/7$ | $24/5$ |
| $s_5$ | $39/4$ | $63/13$ |

Let $\mathcal J$ be the set of fourteen rationals consisting of $3$, $5$ and the twelve entries of the table. Their squares are distinct.

**Lemma 2.** If a graph $G$ has $|P_{j^2}(G)| \le D$ for all $j \in \mathcal J$, then

$$|G| \ \le\ \sqrt 6\, D^{12/7} . \tag{5}$$

*Proof.* Each row satisfies $u^2 = 144/(25 s)$ and $v^2 = 25(1 - s)$ for its slope $s$. (The slopes come from Pythagorean triples, which makes $u$ and $v$ rational.) A direct check gives, for every row,

$$\frac{-9}{u^2 - 9} + \frac{16}{v^2 - 9} \ =\ 1,$$

and no denominator vanishes. Assume $G \ne \varnothing$. Pair points of $G$ with a common value $x = P_9$, as in the proof of Lemma 1, to get a set $V$ of triples $(x, q, q')$ with $|V| \ge |G|^2/D$, since $3 \in \mathcal J$. On a triple the value of $P_t$ at the first point is $x + (t-9)q$ and at the second point it is $x + (t - 9)q'$. For each row put

$$F_s = \bigl(x + (u^2 - 9)q,\ x + (v^2 - 9)q'\bigr) \ \in\ P_{u^2}(G) \times P_{v^2}(G) .$$

By the displayed identity, the combination of its coordinates with weights $-9/(u^2-9)$ and $16/(v^2-9)$ equals $z = x - 9q + 16q'$. So every $F_s$ determines the same $z$. Let $V_z$ be the fibre of $z$. On it, the value $P_{25}$ at the second point is $x + 16q' = z + 9q$. It determines $q$, hence $y$, $x$ and $q'$. So $|V_z| \le |P_{25}(G)| \le D$, since $5 \in \mathcal J$. Also $q'$ alone determines the triple in $V_z$: it determines $y'$, then $x = y' + 9q'$, then $q$ from $z$.

Now fix $z$ and consider the pairs $(q, -25q'/9)$ for the triples in $V_z$. They form a graph of size $|V_z|$, because the second coordinate determines the triple. Since $16/u^2 = 25s/9$, its projection with slope $s$ is

$$q - \frac{25}{9}\, s\, q' \ =\ \frac{\bigl(x + (u^2-9)q\bigr) - z}{u^2},$$

a function of the first coordinate of $F_s$. So with $D_z = \max_s |F_s(V_z)|$, Lemma 1 gives $|V_z| \le D_z^{7/4}$. Therefore

$$|V_z| \ \le\ \min\bigl(D, D_z^{7/4}\bigr) \ \le\ D^{3/7}\, D_z ,$$

as one sees by separating the cases $D_z \ge D^{4/7}$ and $D_z < D^{4/7}$. For each row the sets $F_s(V_z)$ are disjoint for distinct $z$ and lie in a product with at most $D^2$ elements. So $\sum_z D_z \le \sum_s \sum_z |F_s(V_z)| \le 6D^2$. Hence

$$\frac{|G|^2}{D} \ \le\ |V| \ =\ \sum_z |V_z| \ \le\ 6\, D^{17/7},$$

which is (5). $\square$

**Remark (fixed slope lists).** No fixed list of slopes can give a bound linear in $D$. Take $b \ge 2$ distinct rational slopes $t_0, \dots, t_{b-1}$, let $M'$ clear their denominators, and fix an integer base $L_0 \ge 2$. For integer digits $0 \le u_i < L_0$ put $q = M' \sum_i u_i L_0^i$ and $y = -M' \sum_i t_i u_i L_0^i$. These $L_0^b$ points form a graph, and

$$P_{t_k}(y, q) \ =\ M' \sum_{i} (t_k - t_i)\, u_i L_0^i$$

does not depend on the digit $u_k$. So each projection takes at most $L_0^{b-1}$ values, and $|G| = D^{b/(b-1)}$ with $D = L_0^{b-1}$.

## 3. Proofs of Theorems 1 and 2

Let $M$ be the least common multiple of all numerators and denominators of the elements of $\mathcal J$, written in lowest terms. Then $y/j$ and $jq$ are integers for every $j \in \mathcal J$ whenever $y$ and $q$ are multiples of $M$.

**Proof of Theorem 1.** Let $T$ be a large integer. Each element of $A$ covers at most $T+1$ integers of $[0,T^2]$, so $B(T^2) \ge (T^2+1)/(T+1) > T-1$. Choose $T$ elements of $A \cap [0, T^2]$. Let

$$Q = \lbrace q \in M\mathbb Z : T/(16M) \le q \le T/(8M) \rbrace ,$$

a set of size at least $T/(32M^2)$ for large $T$. For each $q \in Q$, group the chosen elements by their residue modulo $4Mq$. There are $4Mq \le T/2$ classes, so at most $T/2$ elements are alone in their class. If $k$ of the chosen elements have a partner in their class for at least $|Q|/4$ values of $q$, then $T|Q|/2 \le k|Q| + (T - k)|Q|/4$, so $k \ge T/3$.

Fix such an element $a$. For each partnering $q$ choose one other element $b$ in the class, and put $y = (b-a)/(4q)$. Then $y$ is a multiple of $M$ with $|y| \le T^2/(4q) \le 4MT$, and for every $j \in \mathcal J$

$$a + \bigl(y/j + jq\bigr)^2 \ =\ b + \bigl(y/j - jq\bigr)^2 ,$$

because the two squares differ by $4yq = b - a$. Both signed roots are integers, and the actual roots are their absolute values. Since $a \ne b$, each such output is represented at least twice, and it is at most $KT^2$ with

$$K = 1 + \max_{j \in \mathcal J} \Bigl(\frac{4M}{j} + \frac{j}{8M}\Bigr)^2 .$$

Let $D_a$ be the number of roots $n \ge 0$ with $a + n^2 \le KT^2$ and $r(a + n^2) \ge 2$. For each $j$ the value $P_{j^2}(y, q) = y + j^2 q = j\,(y/j + jq)$ is $j$ times plus or minus one of these roots, so it takes at most $2D_a$ values as $q$ varies. The pairs $(y, q)$, one for each partnering $q$, form a graph of size at least $|Q|/4$. Lemma 2 with $D = 2D_a$ gives $|Q|/4 \le \sqrt 6\,(2D_a)^{12/7}$, so $D_a \gg T^{7/12}$.

Representations with different elements $a$ are distinct. Summing over the at least $T/3$ elements $a$ found above counts at least a constant times $T \cdot T^{7/12} = T^{19/12}$ distinct representations at repeated outputs up to $KT^2$. An output of multiplicity $r \ge 2$ carries $r \le 2(r-1)$ representations. So $E(KT^2) \gg T^{19/12}$. Taking $T = \lfloor \sqrt{X/K}\rfloor$ and using that $E$ is nondecreasing proves Theorem 1. No constant depends on $A$, and no assumption on multiplicities or spacing was used. $\square$

**Proof of Theorem 2.** By (P') and Theorem 1, for all large integers $N$,

$$B(N) \ \ge\ c\sqrt N + \frac{1}{\pi}\,\frac{d N^{19/24}}{\sqrt{2N}} - O(N^{1/4}) \ =\ c\sqrt N + \frac{d}{\pi\sqrt 2}\, N^{7/24} - O(N^{1/4}).$$

Since $7/24 > 1/4$ and $A(N) = B(N) - 1$, Theorem 2 follows with $d' = d/(2\pi\sqrt 2)$, say. $\square$

## 4. Proof of Theorem 3

The proof compares a bounded test function on the outputs with the smoothed representation density, separately in each residue class of the outputs modulo $d$. The concentrated elements give the test a fixed positive contribution. For the other elements we estimate how often their square translates in a fixed root class hit the same test, using the separation of the starting points of the square-root phases. The letter $H$ now denotes the scale ratio $T/d$, not the function $H(x)$ of Section 1.

### 4.1 Smooth windows in one root class

Write $I = [2,3]$, $D_z(t) = 1/(2\sqrt{t-z})$ for $t > z$, and $\sigma = dW/T^2 = p/H$. Then $H\sigma = p$ and $p/W = 1/T$. For a fixed nonnegative smooth compactly supported function $u$ and a class $0 \le b < d$ define

```math
S^u_{z,b}(t) = \sum_{\substack{n \ge 0 \\ n \equiv b \ ({\rm mod}\ d)}} u\Bigl(\frac{t - z - (n/T)^2}{\sigma}\Bigr), \qquad U_u = \int_{\mathbb R} u .
```

We use two such functions: $\psi$, equal to one on $[-2,2]$, bounded by one and supported on $[-3,3]$, and $\rho$, supported on $[-1,1]$ with integral one. (Normalize the bump $\exp(-1/(1-x^2))$ on $|x| < 1$, and convolve a shorter rescaling of it with the indicator of an interval for the plateau.) Implicit constants may depend on $\psi$ and $\rho$.

We need two estimates. Let $I' \subset I$ be a subinterval, $0 \le y \le 3$, $z_j \in [0,1]$ and $0 \le b, b_j < d$, and suppose $t - y \ge \gamma$ on $I'$ and $|z_j - y| \ge \gamma$ for a fixed $0 < \gamma < 1/4$. Then for $m = 1, 2$, uniformly in all root classes,

$$\int_{I'} \bigl(S^\rho_{y,b} - pD_y\bigr) \prod_{j=1}^{m} S^\psi_{z_j,b_j}\, dt \ =\ O_\gamma\bigl(p^{\,m+1}\, H^{-1/6}\bigr). \tag{6}$$

No separation between the $z_j$ is needed. Second, for one or two factors $S^\psi_{z_j, b_j}$ with $z_j \in [0,1]$, and with $|z_1 - z_2| \ge p$ in the case of two factors, the product can be replaced in integrals over any subinterval of $I$ by $\prod_j p\,U_\psi D_{z_j}$, with error $O(p^m H^{-1/6})$. Both statements also hold with an extra weight in the integrand of bounded $C^1$ norm, with constants depending on that bound.

**Fourier expansion.** Whenever $t - z$ stays between two fixed positive constants, with $e(v) = \exp(2\pi i v)$ and implicit constants depending on these bounds,

$$\frac{S^u_{z,b}(t)}{p} = \sum_{|h| \le H^{2\delta}} \int u(v)\, D_{z+\sigma v}(t)\, e\Bigl(h\bigl(H\sqrt{t - z - \sigma v} - b/d\bigr)\Bigr)\, dv + O(H^{-5}). \tag{7}$$

To see this, write $n = b + d\,j'$, so that $n/T = (j' + b/d)/H$. Let $\phi(s)$ equal $u\bigl((t - z - (s/H)^2)/\sigma\bigr)$ for $s > 0$ and zero otherwise. It is smooth, because it vanishes for small $s$. Then $S^u_{z,b}(t)$ is the value at $b/d$ of the periodic function $\sum_{j'} \phi(j' + \cdot)$, a smooth function of period one. Its Fourier coefficients follow by the change of variable $v = (t - z - (s/H)^2)/\sigma$, for which $ds = -p\,D_{z+\sigma v}(t)\,dv$, after reversing the sign of the index. (Two integrations by parts give absolute convergence for this smooth periodic function at fixed $H$, and the Cesàro means converge to it by convolution with the nonnegative Fejér kernels.) In the coefficient integral, the derivative in $v$ of the phase $hH\sqrt{t-z-\sigma v}$ is $-hp\,D_{z+\sigma v}(t)$. Divided by $hp$ it is bounded away from zero with bounded derivatives. So integrating by parts $k$ times in $v$ gives $O_k\bigl((|h|p)^{-k}\bigr)$ for $h \ne 0$. Taking $k = 600$, the sum over $|h| > H^{2\delta}$ is $O(H^{600\delta - 599 \cdot 2\delta}) = O(H^{-5})$. The term $h = 0$ is $U_u D_z(t) + O(\sigma)$.

**Phases.** For products of at most three expansions consider

$$\Phi(t) = \sum_j h_j \sqrt{t - w_j}, \qquad w_j = z_j + \sigma v_j,$$

where one of the centres may be $y$ and all $t - w_j$ stay between positive constants. Suppose one frequency $h_\ast \ne 0$ has a centre $w_\ast$ separated from all other centres by a positive constant. Then $\max_{1\le k\le 3} |\Phi^{(k)}(t)| \gg 1$ at every $t$. Indeed, up to fixed nonzero factors these derivatives are the sums of $h_j (t-w_j)^{-1/2} u_j^{k-1}$ with $u_j = (t - w_j)^{-1}$. The linear combination with the coefficients of $\prod_{j\ne \ast}(X - u_j)$ isolates the distinguished term times $\prod_{j \ne \ast}(u_\ast - u_j)$. The coefficients are bounded and the product is bounded away from zero. This works even if the other centres coincide. The same reasoning for two terms whose centres are at least $p/2$ apart gives a lower bound $\gg p$. Both arguments apply when some frequencies are zero, since those terms drop out. The perturbations $\sigma v_j$ preserve the needed separations for large $H$.

In either case

$$\int_{I'} a(t)\, e\bigl(H\Phi(t)\bigr)\, dt = O\bigl(H^{-3/10}\bigr) \tag{8}$$

for amplitudes $a$ of uniformly bounded $C^1$ norm, with constants depending on the fixed separation in the first case. All derivatives of orders one to four are $O(H^{2\delta})$. Subdivide $I'$ into $O(H^{3\delta})$ intervals of length at most a small constant times $H^{-3\delta}$. On each, one derivative of order $k \le 3$ stays at least a constant times $p$ in absolute value. For $k = 1$, integration by parts costs $O\bigl(H^{-1}(p^{-1} + H^{2\delta}p^{-2})\bigr)$ per interval. For $k = 2, 3$ the cost is $O\bigl((Hp)^{-1/k}\bigr)$. For a phase whose second derivative is at least $B > 0$ in absolute value, the first derivative is monotone, so remove the set where it is below $B^{1/2}$ in absolute value (of length at most $2B^{-1/2}$) and integrate by parts on the rest, using monotonicity of the reciprocal derivative. For a third derivative at least $B$ in absolute value, remove the set where the second derivative is below $B^{2/3}$ in absolute value (length at most $2B^{-1/3}$) and apply the previous case. Applied to $H\Phi$ with $B \gg Hp$, the worst total is $O\bigl(H^{3\delta - (1-\delta)/3}\bigr) = O(H^{-3/10})$.

**Proof of (6).** Expand every factor by (7) and divide by $p^{m+1}$. The zero mode at $y$ is $D_y + O(\sigma)$, since $U_\rho = 1$, so it cancels against the term $D_y$ that comes from $pD_y$, up to $O(\sigma)$. Its error and the truncation errors cost $O\bigl((\sigma + H^{-5}) H^{4\delta}\bigr)$, by the trivial bounds for the remaining finite sums. Every other tuple of frequencies has a nonzero frequency at $y$, whose centre $y + \sigma v$ is separated from the other centres by about $\gamma$. For fixed $v$-variables, the products of the factors $D$ are amplitudes of bounded $C^1$ norm on $I'$. So (8) applies to each tuple before integration over the compact ranges of the $v$-variables. There are $O(H^{6\delta})$ tuples, and $H^{6\delta - 3/10} \le H^{-1/6}$.

For the replacement statement, expand the one or two factors $S^\psi$ in the same way. The tuple with all frequencies zero gives $\prod_j \bigl(pU_\psi D_{z_j} + O(p\sigma)\bigr)$. A tuple with one nonzero frequency has a single term in its phase. A tuple with two nonzero frequencies has centres at least $p - O(\sigma) \ge p/2$ apart. In both cases (8) applies, and there are $O(H^{4\delta})$ tuples.

### 4.2 The test and its second moment

Let $w = \lfloor W \rfloor$. Partition the nonnegative integers in each residue class modulo $d$ separately into successive cells of $w$ terms. Let $Z$ be a set of at most $C_0/p$ cell starts $a_z \le T^2$, indexed by $z = a_z/T^2 \in [0,1]$. For each output residue $c' \ ({\rm mod}\ d)$ define

```math
F_{c'}(t) = \sum_{z\in Z}\ \sum_{\substack{0 \le b < d,\ \gcd(b,d) = 1 \\ a_z + b^2 \equiv c' \ ({\rm mod}\ d)}} S^\psi_{z,b}(t) .
```

For a family $f = (f_{c'})$ of functions indexed by residues write $\langle f \rangle = d^{-1}\sum_{c' \ ({\rm mod}\ d)}\int_I f_{c'}(t)\,dt$. Let $F^0_{c'}$ be $F_{c'}$ with each summand $S^\psi_{z,b}$ replaced by $p\,U_\psi D_z$. Then

$$\|F^0_{c'}\|_{C^1(I)} \ll_l p|Z|, \qquad \langle F \rangle = \langle F^0 \rangle + o(1), \qquad \langle F^2 \rangle \ll_{C_0, l} 1 . \tag{9}$$

*Unit square roots.* For fixed $z$ and $c'$ at most $4^l$ unit classes $b$ satisfy $b^2 \equiv c' - a_z$. Modulo a power of an odd prime, two unit roots of the same value agree up to sign, because the prime cannot divide both their difference and their sum (whose sum is twice a unit). Modulo $2^e$ with $e \ge 3$, for odd roots one of the difference and the sum has valuation exactly one, so the roots agree up to sign modulo $2^{e-1}$. That leaves at most four classes, and for $e \le 2$ there are at most two units. Combining the prime powers proves the claim, also for $d = 1$. This gives the first estimate in (9).

*First moment.* Each pair $(z, b)$ with $b$ a unit contributes to exactly one residue $c'$. So $\langle F\rangle - \langle F^0\rangle$ is $d^{-1}$ times a sum of at most $|Z|\,d$ differences $\int_I (S^\psi_{z,b} - pU_\psi D_z)$. Each is $O(pH^{-1/6})$ by the replacement statement of Section 4.1. So the difference is $O(p|Z| H^{-1/6}) = o(1)$.

*Second moment, far pairs.* $\langle F^2 \rangle$ is $d^{-1}$ times the sum, over pairs of terms $(z, b)$ and $(z', b')$ in the same residue $c'$, of $\int_I S^\psi_{z,b} S^\psi_{z',b'}$. For fixed $(z,b)$ the residue is fixed, and then at most $4^l$ classes $b'$ are allowed for each $z'$. If $|z - z'| \ge p$, each integral is $O(p^2)$ by Section 4.1. These pairs cost $O(4^l |Z|^2 p^2) = O(4^l C_0^2)$.

*Close pairs.* Let $|z - z'| < p$ and $\Delta = a_{z'} - a_z$, so $|\Delta| < pT^2$. Two roots $n \equiv b$ and $m \equiv b'$ whose windows overlap on $I$ are comparable to $T$, are units modulo $d$, and satisfy

$$|n^2 - m^2 - \Delta| \le 6dW, \qquad n^2 - m^2 \equiv \Delta \pmod d. \tag{10}$$

The first condition holds because $\psi$ is supported on $[-3,3]$ and $\sigma T^2 = dW$. The second holds because both terms lie in the same residue $c'$. The product of two windows has integral at most $6\sigma$, and the pair $(n, m)$ prescribes the residue $c'$. So each pair $(n, m)$ costs $O(\sigma/d)$ in $\langle F^2\rangle$.

If $n = m$, then $\Delta \equiv 0 \pmod d$ and $|\Delta| \le 6dW$. So the two cells lie in the same residue class and their starts differ by at most $6dW$, which leaves $O(1)$ such $z'$ for each $z$, by the grid. For each of them the roots $n \le 2T$ cost $O(T\sigma/d) = O(p)$ in total. Over all $z$ this is $O(p|Z|) = O(C_0)$.

If $q = n - m \ne 0$, put $g = \gcd(2q, d)$ and $Q' = (|\Delta| + 6dW)/T$. Since $n + m \gg T$, we have $|q| \ll Q'$. The congruence reads $2qm + q^2 \equiv \Delta \pmod d$. Call $q$ admissible if it has a solution $m$ coprime to $d$ together with $n = m + q$. For admissible $q$ the possible $m$ lie in a single class modulo $d/g$. The key estimate is

```math
\sum_{\substack{0 < |q| \ll Q' \\ q \ {\rm admissible}}} g \ \ll_l\ Q' . \tag{11}
```

To prove it, let $P$ be an odd prime dividing $d$ and $q$. Then $P$ does not divide $n + m = 2m + q$, since $m$ is a unit. By (10), the exponent of $P$ in $\gcd(q, d)$ equals its exponent in $\gcd(\Delta, d)$, and so does its exponent in $g$. For odd primes $P$ dividing $d$ but not $q$, the exponent in $g$ is zero. At the prime 2, if $4 \mid q$ and $2 \mid d$, then $n + m$ has valuation one, so the exponent of 2 in $g$ again equals that in $\gcd(\Delta, d)$. If $4 \nmid q$, the exponent of 2 in $g$ is at most 2. So $g$ takes $O_l(1)$ values for admissible $q$, also when $\Delta = 0$. A fixed value $g$ forces $g \mid 2q$, which leaves at most $O(Q'/g)$ nonzero $q$ with $|q| \ll Q'$ (none if $g$ is larger than a constant times $Q'$). This proves (11).

If $|\Delta| \le 12dW$, then for each admissible $q$ there are $O(1 + Tg/d) = O(Tg/d)$ choices of $m$, since $m \le 2T$ and $T/d = H \ge 1$. By (11) the total is $O_l(TQ'/d) = O_l(W)$. If $|\Delta| > 12 dW$, then $|q| \asymp Q'$, and the inequality in (10) confines $m$ to an interval of length $O(dW/Q')$. That gives $O(1 + Wg/Q')$ choices of $m$ for each $q$, and the total is $O_l(Q' + W) = O_l(W)$, because $|\Delta| < pT^2$ and $d \le T$. So all pairs with $n \ne m$ cost $O_l(W\sigma/d) = O_l(p^2)$ for each close pair of centres. There are at most $|Z|^2 \le C_0^2/p^2$ such pairs. Summing all cases proves (9).

### 4.3 Comparing the test with the cover

Suppose Theorem 3 fails for some $\eta, C, l$. Then there are covers $A_i$ with $L(A_i) < c + 1/i$ that satisfy its hypothesis. For each $i$ choose a witnessing scale $T = T_i$, step $d = d_i$ and progressions with $H_i = T_i/d_i \ge i\,(K_i + 1)$, where $K_i$ is as in (2). Then $H_i \to \infty$, $T_i \to \infty$ and $K_i/T_i \to 0$, so (2) holds along this sequence. All limits below are along it.

*The concentrated elements.* A progression with common difference $d$ and at most $W$ terms has at most $w$ terms, all in one residue class, so it meets at most two cells. So the indicated elements lie in at most $2C/p$ cells. Put $C_0 = 3C$ and $\lambda = \eta/(6C)$. Discard the cells containing fewer than $\lambda W$ indicated elements, losing at most $(2C/p)\lambda W = \eta T/3$ of them. Let $Z$ be the set of starts of the remaining cells, and call the indicated elements in them *selected*. There are at least $\eta T/2$ selected elements. A selected element $a$ in the cell with start $a_z$ satisfies $a \equiv a_z \pmod d$ and $0 \le a/T^2 - z < \sigma$.

*The density of representations.* For each residue $c' \ ({\rm mod}\ d)$ put

```math
R_{c'}(t) = \frac{1}{W} \sum_{\substack{k \ge 0 \\ k \equiv c' \ ({\rm mod}\ d)}} r(k)\,\rho\Bigl(\frac{t - k/T^2}{\sigma}\Bigr) .
```

Replacing $r$ by one gives $1 + O(1/W)$ uniformly on $I$, since this is a Riemann sum for a smooth function on a mesh of width $1/W$ in the scaled variable. The rest is nonnegative, and its averaged integral is at most $\sigma E(4T^2)/(dW) = E(4T^2)/T^2 = o(1)$ by (2). So $\langle |R - 1| \rangle = o(1)$. Let $P_{c'} = \min(F_{c'}, M_0)$ with a constant $M_0 \ge 2$ fixed below. Since $0 \le P \le F$ and $P \le M_0$,

$$\langle PR \rangle \ \le\ \langle F \rangle + o(1). \tag{12}$$

*Expansion by offsets.* An output $k = a + n^2$ lies in the residue $c'$ exactly when $a + b^2 \equiv c'$ for the class $b$ of $n$. So $R_{c'} = W^{-1}\sum S^\rho_{y,b}$, summed over the pairs $(a, b)$ with $a \in A$, $y = a/T^2$, $0 \le b < d$ (units or not) and $a + b^2 \equiv c'$. Only $a \le 4T^2$ matter on $I$. Let $N_{c'}$ be the number of these pairs with $a \le 4T^2$, divided by $T$. Each pair $(a,b)$ determines its residue, so the average of $N_{c'}$ over $c'$ is $B(4T^2)/T = O(1)$. Call a residue *good* if $N_{c'} \le K_0$, with $K_0$ fixed below. The other residues form a proportion $O(1/K_0)$.

*The fixed contribution.* Let $\iota_{a,b} = 1$ if $a$ is selected and $b$ is a unit, and $\iota_{a,b} = 0$ otherwise. If $\iota_{a,b} = 1$, let $z$ be the centre of $a$. On the support of each window $\rho\bigl((t - y - (n/T)^2)/\sigma\bigr)$ in $S^\rho_{y,b}$, the argument of the window $\psi\bigl((t - z - (n/T)^2)/\sigma\bigr)$ differs from it by $(y - z)/\sigma \in [0, 1]$, so it lies in $[-2, 2]$ where $\psi = 1$. This window belongs to $F_{c'}$, because $a_z + b^2 \equiv a + b^2 \equiv c'$. So $P_{c'} \ge 1 = \iota_{a,b}$ there. For a selected $a$, the roots $n$ with $y + (n/T)^2 \in [2+\sigma, 3-\sigma]$ form an integer interval of length at least $T/5$ for large $T$, since $\sqrt{3-y} - \sqrt{2-y} \ge \sqrt 3 - \sqrt 2 > 1/5$ for $0 \le y \le 1$. Since $T/d \to \infty$ and at least a proportion $\prod_{P \mid d}(1 - 1/P) \ge 2^{-l}$ of each period of length $d$ consists of units, at least $2^{-l}T/10$ of these roots are units. Each of their windows lies inside $I$ and has integral $\sigma$, which counts $\sigma/(dW) = 1/T^2$ in the average. So the indicators $\iota$ contribute at least

$$b_0 = \frac{\eta\, 2^{-l}}{20}$$

to $\langle PR\rangle$, taken over all residues.

*The other contributions.* Fix $0 < \gamma < 1/4$, and for a pair $(a, b)$ in a good residue $c'$ put $I_y = I \cap [y + \gamma, \infty)$. Let $F_{c',y}$ keep only the centres with $|z - y| \ge \gamma$, and let $F^0_{c',y}$ be its zero-mode version. On $I_y$, on the support of $S^\rho_{y,b}$,

$$P_{c'} \ \ge\ \iota_{a,b} + F_{c',y} - \frac{F_{c',y}^2}{M_0 - 1}. \tag{13}$$

Indeed, when $\iota_{a,b} = 1$ the centre of $a$ is at distance less than $\sigma < \gamma$ from $y$, so it is not in $F_{c',y}$, and $F_{c'} \ge \iota_{a,b} + F_{c',y}$ there. Then use $\min(x, M_0 - 1) \ge x - x^2/(M_0 - 1)$ for $x \ge 0$. Outside $I_y$, and in the bad residues, we only use $P_{c'} \ge \iota_{a,b}$ on the support. All terms of $R$ are nonnegative, so these lower bounds may be applied term by term.

Put

```math
\mathcal S(f) \ =\ \frac{1}{dT} \sum_{c' \ {\rm good}}\ \sum_{\substack{a \in A,\ a \le 4T^2,\ 0 \le b < d \\ a + b^2 \equiv c' \ ({\rm mod}\ d)}} \int_{I_y} D_y(t)\, f_{c',y}(t)\, dt ,
```

with the integral taken as zero when $I_y$ is empty. Multiply (13) by $S^\rho_{y,b}/W$ and sum. For both powers of $F_{c',y}$, (6) replaces the factor $S^\rho_{y,b}$ by $pD_y$, because $t - y \ge \gamma$ on $I_y$ and the remaining centres satisfy $|z - y| \ge \gamma$. For fixed $c'$, $F_{c',y}$ has at most $4^l|Z|$ terms. Since the number of pairs $(a, b)$ in good residues is at most $d\,B(4T^2)$ and $p/W = 1/T$, the total error is

$$O_{\gamma, l}\Bigl(\frac{B(4T^2)}{T}\, H^{-1/6}\, \bigl(p|Z| + p^2|Z|^2\bigr)\Bigr) = o(1).$$

In the linear term, Section 4.1 further replaces each $S^\psi_{z,b'}$ by $pU_\psi D_z$, with the weight $D_y$ of bounded $C^1$ norm on $I_y$, at a cost of the same order. On $I_y$ we have $D_y \le 1/(2\sqrt\gamma)$ and $F_{c',y} \le F_{c'}$, and each good residue carries at most $K_0 T$ pairs. We obtain

```math
\begin{aligned}
\langle PR \rangle \ &\ge\ b_0 + \mathcal S(F^0_{\cdot,y}) - \frac{\mathcal S(F^2_{\cdot,y})}{M_0 - 1} - o(1), \\
\mathcal S(F^2_{\cdot,y}) \ &\le\ \frac{K_0}{2\sqrt\gamma}\,\langle F^2 \rangle .
\end{aligned} \tag{14}
```

*The main term.* We show

$$\mathcal S(F^0_{\cdot,y}) \ \ge\ \langle F \rangle - O_{l, C_0}\bigl(K_0^{-1} + \sqrt\gamma\bigr) - o(1). \tag{15}$$

First replace $F^0_{c',y}$ by $F^0_{c'}$ in $\mathcal S$. The added terms are nonnegative and have $|z - y| < \gamma$. For them $y < 1 + \gamma$, so $D_y$ is bounded on $I$. For a fixed centre $z$ its zero mode is $O_l(p)$, uniformly in $c'$. Each $a$ occurs with $d$ classes $b$ across all residues, so the added amount is at most $O_l(p)$ times $T^{-1}$ times the number of elements $a$ with $|a/T^2 - z| < \gamma$, summed over $z \in Z$. By (2) this is $O_l(p|Z|)\bigl(O(\sqrt\gamma) + o(1)\bigr)$.

Next compare $\mathcal S(F^0)$ with $d^{-1}\sum_{c' \ {\rm good}} \int_I F^0_{c'} R_{c'}$. On $I_y$ the difference is a sum of the integrals of $(S^\rho_{y,b} - pD_y) F^0_{c'}$, each $O_{\gamma, l, C_0}(pH^{-1/6})$ by the expansion (7) at $y$ alone, with the weight $F^0_{c'}$ of bounded $C^1$ norm from (9). After normalization this is $o(1)$. On $I \setminus I_y$, a contributing root has $n \le T\sqrt{\gamma + \sigma}$. Each such window counts at most $\sup F^0 \cdot \sigma/(dW) = O_{l,C_0}(T^{-2})$, so this part is $O_{l,C_0}(\sqrt\gamma) + o(1)$, using $B(4T^2) = O(T)$. Finally, by $\langle |R - 1|\rangle = o(1)$, the bound $\sup F^0 = O_{l,C_0}(1)$ and the proportion $O(1/K_0)$ of bad residues,

$$\frac 1d \sum_{c' \ {\rm good}} \int_I F^0_{c'} R_{c'} \ \ge\ \langle F^0 \rangle - O_{l,C_0}(K_0^{-1}) - o(1) .$$

With $\langle F^0 \rangle = \langle F \rangle + o(1)$ from (9), this proves (15). It uses no equidistribution of the elements modulo the growing step $d$.

*Conclusion.* By (9), (12), (14) and (15), and since $\langle F \rangle$ is bounded,

$$b_0 \ \le\ O_{l, C_0}\bigl(K_0^{-1} + \sqrt\gamma\bigr) + \frac{K_0\, O_{l,C_0}(1)}{2\sqrt\gamma\,(M_0 - 1)} + o(1).$$

Choose $K_0$ large and $\gamma$ small so that the first term is below $b_0/3$. Then choose $M_0$ large so that the second term is below $b_0/3$. These choices depend only on $\eta, C, l$ and are made before passing to the limit. Letting $i \to \infty$ gives a contradiction, which proves Theorem 3. $\square$

## 5. Proof of Theorem 4

Put $X = 2T^2$ and $K_\eta = \lceil 4 + (18/\eta)^2 \rceil$. We distinguish four cases. In each, the bound obtained is for $E(X)$, $E(4T^2)$ or $E(K_\eta T^2)$, and all three are at most $E(K_\eta T^2)$.

*Many small elements.* If $B(X) > 4T$, each element $a \le X$ has at least $\sqrt 2\,T$ roots $n$ with $a + n^2 \le 4T^2$. So there are more than $4\sqrt 2\,T^2$ representations of the at most $4T^2 + 1$ outputs up to $4T^2$, and $E(4T^2) \ge T^2$ for large $T$. From now on assume $B(X) \le 4T$.

*Large modulus, $d \ge \eta T/64$.* At least $\eta T$ elements of $[0, T^2]$ in one class modulo $d$ force $(\eta T - 1)d \le T^2$, so $d \le 2T/\eta$ for large $T$. At least $\eta T/4$ of the indicated elements are congruent modulo $4d$. For each pair $a < a'$ of them write $a' - a = 4dh$. Then $1 \le h \le T^2/(4d) \le 16T/\eta$ and

$$a + (d+h)^2 \ =\ a' + (d-h)^2 .$$

The output is at most $T^2 + (18T/\eta)^2 \le K_\eta T^2$, and it is represented at least twice. Distinct pairs give distinct representations $(a, d+h)$, since $a$ and $d + h$ determine $a'$. There are at least $\eta^2T^2/40$ pairs for large $T$, so $E(K_\eta T^2) \ge \eta^2 T^2/80$.

*A large prime factor.* Now assume $d < \eta T/64$, and suppose $d$ has a prime factor $P \ge 64/\eta$. Then $P$ is odd and $P < \eta T/64$. Let $\chi$ be the Legendre symbol modulo $P$: zero at zero, one on nonzero squares and $-1$ on nonsquares. It sums to zero over a period. For every $v$,

```math
\sum_{n=0}^{P-1} \chi(n^2 + v) \ =\ \begin{cases} P - 1 & v \equiv 0, \\ -1 & v \not\equiv 0 . \end{cases}
```

Indeed $\chi(w) + 1$ is the number of square roots of $w$ modulo $P$, so the sum plus $P$ is the number of solutions of $(m - n)(m + n) = v$. For $v \not\equiv 0$ this is $P - 1$, and for $v \equiv 0$ it is $2P - 1$. A partial sum over $L_0$ consecutive $n$ differs from $L_0/P$ times the full period sum by at most $2P$. For $a \le X$ in $A$ put $L_a = \lfloor\sqrt{X - a}\rfloor + 1$, the number of roots with $a + n^2 \le X$. Let $b$ be the indicated residue. Summing over the elements,

```math
\begin{aligned}
\sum_{k=0}^{X} r(k)\,\chi(k - b) \ &\ge\ \sum_{\substack{a \in A,\ a \le X \\ a \equiv b \ ({\rm mod}\ P)}} L_a \ -\ \frac 1P \sum_{a \in A,\ a\le X} L_a \ -\ 2P\,B(X) \\
&\ge\ \eta T^2 - \frac{8T^2}{P} - 8PT \ \ge\ \frac{3\eta T^2}{4} .
\end{aligned}
```

Here the indicated elements are $\equiv b \pmod P$ and have $L_a \ge T$, all elements up to $X$ have $L_a \le 2T$, and $B(X) \le 4T$. The last step uses $8/P \le \eta/8$ and $8P < \eta T/8$. The sum of $\chi(k - b)$ over $0 \le k \le X$ has absolute value at most $P$, and $r(k) - 1 \ge 0$. So $E(X) \ge 3\eta T^2/4 - P \ge \eta T^2/2$.

*Only small prime factors.* For each prime $P < 64/\eta$ let $s_P$ be the least positive integer with $P^{s_P} \ge 8/\eta$, and put

$$D_\eta = 1 + \prod_{P < 64/\eta,\ P \ {\rm prime}} P^{2s_P - 1} .$$

If $d \ge D_\eta$ and all prime factors of $d$ are below $64/\eta$, then some such $P$ divides $d$ to a power at least $2s_P$. So $Q^2 \mid d$ with $Q = P^{s_P}$, and $8/\eta \le Q < 512/\eta^2$. Every indicated element $a$ together with any root $n \le T$ divisible by $Q$ gives an output $a + n^2 \le X$ with $a + n^2 \equiv b \pmod {Q^2}$. That is at least $\eta T \cdot T/Q$ representations, on at most $2T^2/Q^2 + 1$ outputs. So

$$E(X) \ \ge\ \frac{\eta T^2}{Q} - \frac{2T^2}{Q^2} - 1 \ \ge\ \frac{\eta T^2}{2Q}$$

for $T$ large in terms of $\eta$, since $2/Q \le \eta/4$.

The four cases give Theorem 4 with $\alpha_\eta = \min\bigl(\eta^2/80,\ \eta/2,\ \eta^3/1024\bigr)$, which is at most one. The constants and the threshold depend only on $\eta$, uniformly in $d$ and in the cover. $\square$

## 6. Scope

- Theorems 1, 2 and 4 hold for every cover, with constants and thresholds that are absolute (or depend only on $\eta$ in Theorem 4). They concern covers of all nonnegative integers, as in the problem. The absolute thresholds in Theorems 1 and 2 are very large: the set $Q$ in Section 3 is nonempty only when $T \ge 8M^2$, with $M = 270106200$.
- Theorem 3, and the gap that follows from Theorem 4, are statements about each single cover that satisfies the condition. The proof of Theorem 3 argues by contradiction with a sequence of covers whose limsup approaches $4/\pi$, with scales chosen after each cover, so it needs neither an attained minimum nor a common starting scale.
- Here is a cover with finite limsup that fails the condition of Theorem 3 with $d = 1$, but satisfies it with growing $d$. For $j \ge 3$ put $V = 4^j$, $Q = 2^j$ and $B_0 = V^2/2$, and take the block of elements $a$ with $B_0 \le a \le B_0 + 8VQ$ and $a \ ({\rm mod}\ Q) \in \lbrace 0, 1, \dots, 7\rbrace$. Let $A$ be the union of these blocks over all $j \ge 3$ together with all nonnegative integers below $4^6$. (This example is not used in any proof above.)

  *It is a cover.* Let $V^2 \le k < 16V^2$ and choose $r \in \lbrace 0, \dots, 7\rbrace$ with $k - r \equiv 1 \pmod 8$. Then $k - r$ has a square root modulo $Q$: start with the root 1 modulo 8. Given an odd root $n$ modulo $2^b$ with $b \ge 3$, both $n$ and $n + 2^{b-1}$ are roots modulo $2^b$, and their squares differ by $2^b n + 2^{2b-2} \equiv 2^b \pmod{2^{b+1}}$, so one of them is a root modulo $2^{b+1}$. Let $n$ be the largest nonnegative integer in this root class with $n \le \sqrt{k - B_0}$. Since $\sqrt{k - B_0} \ge V/\sqrt 2 \ge Q$, such an $n$ exists and $\sqrt{k-B_0} - n < Q$. Then $a = k - n^2$ satisfies $0 \le a - B_0 = \bigl(\sqrt{k-B_0} - n\bigr)\bigl(\sqrt{k-B_0} + n\bigr) < 2Q\sqrt{16V^2} = 8VQ$ and $a \equiv r \pmod Q$. So the block for $j$ covers $[16^j, 16^{j+1})$, and these intervals together with the initial range cover all nonnegative integers.

  *Its limsup is finite.* Each block has at most $8(8V + 1)$ elements and starts at $V^2/2$, so $A(N) = O(\sqrt N)$.

  *It fails the condition with $d = 1$.* Only blocks with $V \le \sqrt 2\, T$ meet $[0, T^2]$, and the blocks with $V \le T^{1/2}$ contain $O(T^{1/2})$ elements in total. For a larger block $Q > T^{1/4}$, so a union of at most $C T^\delta$ intervals of length $T^{1-\delta}$ meets it in at most $8CT^\delta\bigl(T^{1-\delta}/Q + 1\bigr) = O_C(T^{3/4})$ elements. There are $O(\log T)$ such blocks, so the union holds $o(T)$ elements, fewer than $\eta T$ for large $T$, for every fixed $\eta, C > 0$.

  *It satisfies the conditions of Theorems 3 and 4 with $d = Q$.* Take $T = V$ and $d = Q = 2^j$, so $H = 2^j$ and $l = 1$. For large $j$ the block lies in $[0, T^2]$ and has more than $64T$ elements. Each of its eight residue classes modulo $d$ is a progression of at most $8V + 1$ terms, which splits into $O(1/p)$ progressions of at most $W$ terms. So Theorem 3 applies with $\eta = 64$ and a suitable absolute $C$. One residue class modulo $d$ alone holds at least $T$ elements, so Theorem 4 applies with $\eta = 1$.
- The limiting profile (2) and identity (3) alone do not force the condition of Theorem 3. The set of values $\lfloor (j/c)^2 \rfloor$, $j \ge 0$, has counting function $c\sqrt x + O(1)$. For a fixed $\theta > 0$, its values $a \ge \theta T^2$ have consecutive gaps at least $c_\theta T$ for large $T$, by differencing consecutive squares. Each progression of the condition lies in an interval of length at most $dW$. So a union of at most $C/p$ of them holds at most $O_{\theta, C}(1/p + d) = o(T)$ of these larger values, since $1/p \le T^{\delta}$ and $d = T/H = o(T)$ when $H \to \infty$. The values below $\theta T^2$ number at most $c\sqrt\theta\, T + O(1)$. Letting $\theta \to 0$ shows that the union holds a vanishing proportion. This example tests only the profile. It is not claimed to be a cover.
- A sufficient step towards a uniform gap would be a bound $E(N) \ge \alpha N$, with $\alpha > 0$ absolute, for every cover and arbitrarily large $N$. By Proposition 1 such a bound is also necessary.
