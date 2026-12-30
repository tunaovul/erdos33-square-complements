# Lower bounds for additive complements of the squares

30 December 2026. Not peer reviewed. No human expert has read this proof. See [README.md](README.md) for how it was found and checked.

## Setting

A set $A$ of nonnegative integers is an *additive complement of the squares*, or a *cover*, if every nonnegative integer $k$ can be written as $k = a + n^2$ with $a \in A$ and an integer $n \ge 0$. This is the condition of [Erdős problem 33](https://www.erdosproblems.com/33), which asks for the smallest possible value of

$$L(A) = \limsup_{N\to\infty} \frac{A(N)}{\sqrt N}, \qquad A(N) = |A \cap [1,N]| .$$

Write $c = 4/\pi$. The bound $L(A) \ge c$ is known (it is attributed to Cilleruelo and to Habsieger) and is rederived below. We use

$$B(x) = |A\cap[0,x]|, \qquad r(k) = \bigl|\lbrace (a,n) : a\in A,\ n\ge 0,\ a+n^2=k \rbrace\bigr|, \qquad E(x) = \sum_{0\le k\le x} \bigl(r(k)-1\bigr).$$

Coverage of $k=0$ gives $0 \in A$, so $B(x) = 1 + A(\lfloor x\rfloor)$, and coverage gives $r(k) \ge 1$ for all $k$. So $E(x) \ge 0$ counts the representations beyond the first one at each output. All constants below are absolute unless their dependence is shown.

## Results

**Theorem 1.** There are absolute constants $d > 0$ and $X_0$ such that every cover satisfies

$$E(X) \ \ge\ d\, X^{11/14} \qquad (X \ge X_0).$$

**Theorem 2.** There are absolute constants $d' > 0$ and $N_0$ such that every cover satisfies

$$A(N) \ \ge\ \frac{4}{\pi}\sqrt N + d'\, N^{2/7} \qquad (\text{integers } N \ge N_0).$$

**Theorem 3.** For all $\eta, C > 0$ there is $\epsilon = \epsilon(\eta, C) > 0$ with the following property. Put $\delta = 1/100$. If a cover $A$ has, for arbitrarily large real $T$, at least $\eta T$ of its elements in $[0,T^2]$ inside a union of at most $C T^{\delta}$ intervals of length $T^{1-\delta}$, then $L(A) \ge c + \epsilon$.

The intervals in Theorem 3 may change completely from one scale $T$ to the next, and the elements may sit anywhere inside them.

**Remark.** Let $e(A) = \limsup_{N\to\infty} E(N)/N$. Inequality (1) below gives $L(A) \ge c + c\, e(A)$. So a lower bound $e(A) \ge \alpha > 0$ valid for all covers would give a uniform gap $L(A) \ge c + c\alpha$. Theorem 1 gives growth $N^{11/14}$ only, which is not enough for this, and the correction in Theorem 2 vanishes after division by $\sqrt N$. The question of a uniform gap above $4/\pi$, and the value of the infimum, stay open.

## 1. The baseline and the limiting profile

For $H(x) = \sum_{a \le x,\ a\in A} \sqrt{x-a}$, counting the roots $n\ge 0$ with $a + n^2 \le x$, including $n = 0$, gives

$$H(x) \ \le\ \lfloor x\rfloor + 1 + E(x) \ \le\ H(x) + B(x), \qquad H(x) = \int_0^x \frac{B(t)}{2\sqrt{x-t}}\,dt .$$

If $L(A) < C$ then $B(x) \le C\sqrt x + O_{A,C}(1)$, and the substitution $t = x\sin^2\theta$ gives the factor $\pi/4$ in

$$0 \ \le\ E(x) \ \le\ \Bigl(\frac{C\pi}{4} - 1\Bigr) x + O_{A,C}\bigl(\sqrt x + 1\bigr). \tag{1}$$

This proves $L(A) \ge c$, and with $e(A)$ as in the Remark it gives $e(A) \le C\pi/4 - 1$ for every $C > L(A)$, that is $L(A) \ge c + c\,e(A)$.

Now suppose covers $A_i$ satisfy $L(A_i) < c + 1/i$, and choose scales $T = T_i \to \infty$ so large, after each cover is chosen, that the constant $K_i$ in $B_i(x) \le (c+1/i)\sqrt x + K_i$ satisfies $K_i/T_i \to 0$. Then for every fixed $R > 0$

$$E_i(RT^2) = o(T^2), \qquad \frac{B_i(tT^2)}{T} \ \longrightarrow\ c\sqrt t \quad \text{uniformly for } 0 \le t \le R. \tag{2}$$

The first statement is (1). For the second, the integral defining $H_i(RT^2)/T^2$ tends to $R$ by coverage and the upper bound. So the integral of the nonnegative deficit $(c+1/i)\sqrt t + K_i/T - B_i(tT^2)/T$ against $dt/(2\sqrt{R-t})$ tends to zero. This gives convergence in $L^1$, and monotonicity of $B_i$ upgrades it to uniform convergence: a deficit bounded below at a point away from zero persists on an interval of fixed length to its left, by uniform continuity of $c\sqrt t$, and near zero the upper bound suffices.

Consequently the measures $\mu_i = T^{-1}\sum_{a \in A_i} \delta_{a/T^2}$ converge on bounded intervals, against continuous functions, to $d\mu(y) = 2\,dy/(\pi\sqrt y)$. This profile satisfies

$$\int_0^t \frac{d\mu(y)}{2\sqrt{t-y}} = 1 \qquad (t > 0). \tag{3}$$

## 2. Proof of Theorem 1

Let $T$ be a large integer. Each element of $A$ covers at most $T+1$ integers of $[0,T^2]$, so $B(T^2) \ge (T^2+1)/(T+1) > T-1$. Choose $T$ elements of $A \cap [0, T^2]$. Set $J = 2\cdot 13\cdot 97$ and

$$Q = \lbrace q\in\mathbb Z : T/(16J) \le q \le T/(8J) \rbrace ,$$

a set of size at least $T/(32J)$ for large $T$. For each $q \in Q$, group the chosen elements by their residue modulo $4Jq$. There are $4Jq \le T/2$ classes, so at most $T/2$ elements are alone in their class. Summing over $q$, at least $T/3$ of the chosen elements $a$ have a partner in their class for at least $|Q|/4$ values of $q$.

Fix such an $a$. For each partnering $q$ choose one other element $b$ in the class, and put $h = (b-a)/(4q)$. Then $h$ is a multiple of $J$ with $|h| \le 4JT$, and for every $j \in \lbrace 1, 2, 13, 97\rbrace$

$$a + \bigl(h/j + jq\bigr)^2 \ =\ b + \bigl(h/j - jq\bigr)^2 ,$$

because the two squares differ by $4hq = b - a$. The actual roots are the absolute values. Since $a \ne b$, each such output is represented at least twice, and it is at most $KT^2$ with $K = 1 + (4J+97)^2$. Let $D_a$ be the number of roots $n \ge 0$ at $a$ that give repeated outputs up to $KT^2$. Then each signed value $h + j^2 q = j(h/j + jq)$ takes at most $2D_a$ values as $q$ varies.

**Projection estimate.** Write $D = 2D_a$, $x = h + 169q$, and let $G$ be the set of selected pairs $(x, q)$, one for each partnering $q$. So $q$ determines $x$. The four maps

$$P_j(x,q) = x + (j^2 - 169)\,q \qquad (j = 1, 2, 13, 97)$$

have images of size at most $D$ on $G$. The coefficients $j^2-169$ are $-168, -165, 0, 9240$. Let $V$ be the set of triples $(x, q, q')$ with $(x,q)$ and $(x,q')$ both in $G$, allowing $q = q'$. Since $P_{13} = x$, the Cauchy–Schwarz inequality over the fibres of $x$ gives $|V| \ge |G|^2/D$. Put

$$\nu = q + q' - x/168, \qquad f = \bigl(P_2(x,q),\, P_{97}(x,q')\bigr), \qquad g = \bigl(P_{97}(x,q),\, P_2(x,q')\bigr).$$

Each of $f$ and $g$ determines $\nu$, because

$$-\frac{1}{165} + \frac{1}{9240} \ =\ \frac{-56+1}{9240} \ =\ -\frac{1}{168},$$

so that $\nu = -f_1/165 + f_2/9240 = g_1/9240 - g_2/165$. Together $f$ and $g$ determine the triple, since $g_1 - f_1 = 9405\,q$. For fixed $\nu$, the value $P_1(x,q') = x - 168q'$ determines $q = \nu + P_1(x,q')/168$, hence $x$ (as $q$ determines $x$) and then $q'$. So every fibre $V_\nu$ of $\nu$ has at most $D$ elements, and also at most $|f(V_\nu)|\,|g(V_\nu)|$. Taking the geometric mean of the two bounds and using Cauchy–Schwarz,

$$|V| \ \le\ \sqrt D\, \Bigl(\sum_\nu |f(V_\nu)| \cdot \sum_\nu |g(V_\nu)|\Bigr)^{1/2} \ \le\ D^{5/2},$$

because the sets $f(V_\nu)$ for distinct $\nu$ are disjoint subsets of $P_2(G)\times P_{97}(G)$, and the sets $g(V_\nu)$ are disjoint subsets of $P_{97}(G)\times P_2(G)$. Both products have at most $D^2$ elements. Hence $|G| \le D^{7/4}$, and $D_a \ge (|Q|/4)^{4/7}/2$.

**Counting.** Representations with different elements $a$ are distinct. Summing over the at least $T/3$ chosen elements counts at least a constant times $T \cdot T^{4/7} = T^{11/7}$ repeated representations up to $KT^2$. An output of multiplicity $r \ge 2$ is counted at most $r \le 2(r-1)$ times. So $E(KT^2) \gg T^{11/7}$. Taking $T = \lfloor \sqrt{X/K}\rfloor$ and using that $E$ is nondecreasing proves Theorem 1. No constant depends on $A$, and no assumption on multiplicities or spacing was used.

## 3. Proof of Theorem 2

Let $N$ be a large integer, put $s = \sqrt N$ and $w(k) = (N + s - k)^{-1/2}$ for $0 \le k \le N$. For an element $a \le N$ with $u = N - a$, the function $v \mapsto (u + s - v^2)^{-1/2}$ is nondecreasing on $[0, \sqrt u]$, so

$$\sum_{0 \le n \le \sqrt u} \frac{1}{\sqrt{u + s - n^2}} \ \le\ \int_0^{\sqrt u} \frac{dv}{\sqrt{u+s-v^2}} + \frac{1}{\sqrt s} \ \le\ \frac{\pi}{2} + \frac{1}{\sqrt s}.$$

Summing over the elements $a \le N$ bounds the total weight $\sum_{k \le N} r(k)\,w(k)$ from above. From below, one representation per output contributes at least $\int_0^N w = 2(\sqrt{N+s} - \sqrt s)$, since $w$ is increasing, and each of the $E(N)$ excess representations has weight at least $1/\sqrt{N+s}$, the minimum of $w$. Thus

$$\Bigl(\frac{\pi}{2} + N^{-1/4}\Bigr) B(N) \ \ge\ 2\bigl(\sqrt{N+s} - \sqrt s\bigr) + \frac{E(N)}{\sqrt{N+s}}. \tag{P}$$

Divide (P) by $\pi/2 + N^{-1/4}$. Since $2(\sqrt{N+s} - \sqrt s) = 2\sqrt N - 2N^{1/4} + O(1)$, the first term on the right becomes $c\sqrt N - O(N^{1/4})$. The factor in front of the second term is $(2/\pi)\bigl(1 + (2/\pi)N^{-1/4}\bigr)^{-1} \ge 1/\pi$ for large $N$, and that term is nonnegative. So

$$B(N) \ \ge\ c\sqrt N + \frac{1}{\pi}\,\frac{E(N)}{\sqrt{N+s}} - O(N^{1/4}).$$

By Theorem 1, $E(N)/\sqrt{N+s} \ge d N^{11/14}/\sqrt{2N} = d N^{2/7}/\sqrt 2$. Since $2/7 > 1/4$ and $A(N) = B(N) - 1$, Theorem 2 follows with $d' = d/(2\pi\sqrt 2)$, say.

## 4. Proof of Theorem 3

The proof uses a bounded test function on the output range $[2T^2, 3T^2]$. The concentrated elements must give the test a positive contribution, and for the other elements we estimate how often their square translates hit the same test, using the separation of the starting points of the square-root phases.

### 4.1 Smooth windows

Write $I = [2,3]$, $W = T^{1-\delta}$, $\sigma = W/T^2$ and $p = T\sigma = T^{-\delta}$. For a fixed nonnegative smooth compactly supported function $u$ define

$$S^u_z(t) = \sum_{n \ge 0} u\Bigl(\frac{t - z - (n/T)^2}{\sigma}\Bigr), \qquad D_z(t) = \frac{1}{2\sqrt{t-z}} \quad (t > z).$$

We use two such functions: $\psi$, equal to one on $[-2,2]$, bounded by one and supported on $[-3,3]$, and $\rho$, supported on $[-1,1]$ with integral one. (Normalize the bump $\exp(-1/(1-x^2))$ on $|x| < 1$, and convolve a shorter rescaling of it with the indicator of an interval for the plateau.)

We need two estimates. Let $I' \subset I$ be a subinterval, $0 \le y \le 3$ and $z_j \in [0,1]$, and suppose $t - y \ge \gamma$ on $I'$ and $|z_j - y| \ge \gamma$ for a fixed $0 < \gamma < 1/4$. Then for $l = 1, 2$, uniformly,

$$\int_{I'} \bigl(S^\rho_y - pD_y\bigr) \prod_{j=1}^{l} S^\psi_{z_j}\, dt \ =\ O_\gamma\bigl(p^{\,l+1}\, T^{-1/6}\bigr). \tag{4}$$

No separation between the $z_j$ is needed. Also, for any collection $Z \subset [0,1]$ of at most $C_0/p$ distinct multiples of $\sigma$,

$$F(t) = \sum_{z\in Z} S^\psi_z(t), \qquad \int_I F^2\, dt \le C_1(C_0), \qquad \int_I F\, dt \le C_2\, p\,|Z|, \tag{5}$$

with $C_2$ absolute. Implicit constants may depend on $\psi$ and $\rho$.

**Fourier expansion.** Whenever $t - z$ stays between two fixed positive constants, with $e(v) = \exp(2\pi i v)$ and implicit constants depending on these bounds,

$$\frac{S^u_z(t)}{p} = \sum_{|h| \le T^{2\delta}} \int u(v)\, D_{z+\sigma v}(t)\, e\bigl(hT\sqrt{t - z - \sigma v}\bigr)\, dv + O(T^{-5}). \tag{6}$$

To see this, periodize the function of $s$ equal to $u\bigl((t - z - (s/T)^2)/\sigma\bigr)$ for $s > 0$ and zero otherwise, by summing its integer translates. Its Fourier coefficients follow by the change of variable $v = (t - z - (s/T)^2)/\sigma$, and the sign of $h$ does not matter. The Fourier series gives the value at zero. (Two integrations by parts give absolute convergence for this smooth periodic function at fixed $T$, and the Cesàro means converge to it by convolution with the nonnegative Fejér kernels.) In the coefficient integral, integrating by parts $k$ times in $v$ gives $O_k\bigl((|h|p)^{-k}\bigr)$ for $h \ne 0$, since the derivative of the phase divided by $hp$ is $-D_{z+\sigma v}(t)$, which is bounded away from zero with bounded derivatives. Taking $k = 600$ gives the tail bound. The term $h = 0$ is $D_z(t)\int u + O(\sigma)$.

**Phases.** For products of at most three expansions consider

$$\Phi(t) = \sum_j h_j \sqrt{t - w_j}, \qquad w_j = z_j + \sigma v_j,$$

where one of the centres may be $y$ and all $t - w_j$ stay between positive constants. Suppose one frequency $h_\ast \ne 0$ has a centre $w_\ast$ separated from all other centres by a positive constant. Then $\max_{1\le k\le 3} |\Phi^{(k)}(t)| \gg 1$. Indeed, up to fixed nonzero factors these derivatives are the sums of $h_j (t-w_j)^{-1/2} u_j^{k-1}$ with $u_j = (t - w_j)^{-1}$. The linear combination with the coefficients of $\prod_{j\ne \ast}(U - u_j)$ isolates the distinguished term times $\prod_{j \ne \ast}(u_\ast - u_j)$, the coefficients are bounded and the product is bounded away from zero. The same reasoning for two terms whose centres are at least $p/2$ apart gives a lower bound $\gg p$. Both arguments apply when some frequencies are zero.

In either case

$$\int_{I'} a(t)\, e\bigl(T\Phi(t)\bigr)\, dt = O\bigl(T^{-1/5}\bigr) \tag{7}$$

for uniformly bounded $C^1$ amplitudes $a$, with constants depending on the fixed separation in the first case. All derivatives of orders one to four are $O(T^{2\delta})$. Subdivide $I'$ into $O(T^{3\delta})$ intervals of length at most a small constant times $T^{-3\delta}$. On each, one derivative of order $k \le 3$ stays at least a constant times $p$ in absolute value. For $k = 1$, integration by parts costs $O\bigl(T^{-1}(p^{-1} + T^{2\delta}p^{-2})\bigr)$ per interval. For $k = 2, 3$ the cost is $O\bigl((Tp)^{-1/k}\bigr)$: for a phase whose second derivative is at least $B > 0$ in absolute value, the first derivative is monotone, so remove the set where it is below $B^{1/2}$ in absolute value (of length at most $2B^{-1/2}$) and integrate by parts on the rest, using monotonicity of the reciprocal derivative. For a third derivative at least $B$ in absolute value, remove the set where the second derivative is below $B^{2/3}$ in absolute value (length at most $2B^{-1/3}$) and apply the previous case. Applied to $T\Phi$ with $B \gg Tp$, the subdivision cost still gives (7).

**Proof of (4).** After division by $p^{l+1}$, the nonzero frequencies at $y$ satisfy (7) with $y + \sigma v$ distinguished. The products of the factors $D$ have bounded $C^1$ norms before integration over the compact ranges of $v$. With three factors there are $O(T^{6\delta})$ terms, and in the case of fixed separation the subdivision gives $O\bigl(T^{3\delta - (1-\delta)/3}\bigr) = O(T^{-3/10})$ per term, which is more than enough. The error of the constant term at $y$ and the truncation errors cost $O\bigl((\sigma + T^{-5}) T^{4\delta}\bigr)$ after normalization, by the trivial bounds for the finite sums.

**Proof of (5).** One window has integral $O(T\sigma) = O(p)$ by counting the possible roots, and is bounded by one for large $T$, because the relevant positions $(n/T)^2$ have spacing $\gg 1/T$. For two centres at distance at least $p$, (6) and (7) give $O(p^2)$ for the integral of the product, as the nonconstant terms cost $O(T^{4\delta - 1/5})$ after normalization. At distance $d \le 12\sigma$ use the bound for one window, with at most 25 such neighbours per centre. For $12\sigma < d < p$, an overlap needs integers $n > m$, both of order $T$, with

$$\bigl|(n - m)(n + m) - dT^2\bigr| \le 6W .$$

So $q = n - m$ lies between fixed positive multiples of $dT$, and for each $q$ there are $O(1 + W/q)$ choices of $m$. That is $O(dT + W) = O(W)$ pairs in total (if the range contains a positive integer then $dT$ is bounded below), each contributing $O(\sigma)$ to the integral, hence $O(W\sigma) = O(p^2)$ for that pair of centres. Summing proves (5).

### 4.2 The bounded test

Suppose Theorem 3 fails for some $\eta, C$. Then there are covers $A_i$ with $L(A_i) < c + 1/i$ satisfying the concentration condition, and we take the scales $T$ as in (2), each so large that it also witnesses the concentration condition. Use the grid of half-open intervals of length $W$ starting at zero. At most $3C/p$ grid cells contain the indicated elements (use the cells that meet the given intervals and contain indicated elements). Put $\lambda = \eta/(6C)$. Discard the cells containing fewer than $\lambda W$ indicated elements, losing at most $\eta T/2$ of them. Scale the left endpoints of the remaining cells by $T^{-2}$ to get centres in $[0,1]$.

Partition $[0,1]$ into $J_0$ intervals of length $\gamma = 1/J_0$, with $J_0$ large and fixed below. For each $i$ choose a part containing centres responsible for at least $\eta T/(2J_0)$ retained elements. Let $U$ be the closure of this part, $Z$ its set of centres, and $m$ the number of these elements. Then

$$\frac{m}{T} \ \ge\ \frac{\eta}{2J_0}, \qquad p\,|Z| \ \le\ \frac{m}{\lambda T}.$$

Let $F$ be as in (5) with $C_0 = 3C$, and test against $P = \min(F, M)$ with a constant $M \ge 1$ fixed below. Then $F - F^2/M \le P \le F$.

The smoothed density of representations

$$R(t) = \frac{1}{W} \sum_{a \in A_i} S^\rho_{a/T^2}(t) = \frac{1}{W} \sum_{k \ge 0} r_i(k)\, \rho\Bigl(\frac{t - k/T^2}{\sigma}\Bigr)$$

satisfies $\int_I |R - 1|\, dt = o(1)$: replacing $r_i$ by one gives $1 + O(1/W)$ uniformly (a Riemann sum for a smooth function on a mesh of width $1/W$), and the rest is at most $E_i(4T^2)/T^2 = o(1)$ by nonnegativity. Consequently

$$\int_I P R\, dt \ \le\ \int_I F\, dt + o(1). \tag{8}$$

*Lower bound, concentrated elements.* For each of the $m$ elements, $y = a/T^2$, the test is at least one wherever $S^\rho_y > 0$ on $I$, because $|y - z| \le \sigma$ for its centre $z$ and $\psi = 1$ on $[-2,2]$. The number of $n$ with $y + (n/T)^2 \in [2 + \sigma, 3 - \sigma]$ is at least $T/5$ for large $T$, and each such bump has integral $\sigma$. So these elements contribute at least $m/(5T)$ to the left side of (8).

*Lower bound, the other elements.* Use the elements with $0 \le y = a/T^2 \le 3$ and ${\rm dist}(y, U) \ge \gamma$, each restricted to $I_y = I \cap [y + \gamma, \infty)$. For large $T$ they are disjoint from the $m$ elements above. On $I_y$ use $P \ge F - F^2/M$, expand the two powers and apply (4). Their total contribution is at least

```math
\int_I \Bigl(F - \frac{F^2}{M}\Bigr) H^{\ast}_i(t)\, dt - o(1), \qquad H^{\ast}_i(t) = \int_{\substack{0 \le y \le t - \gamma \\ {\rm dist}(y,U) \ge \gamma}} D_y(t)\, d\mu_i(y),
```

because $p/W = 1/T$, and summing the errors in (4) costs $O_\gamma\bigl((B_i(3T^2)/T)\, T^{-1/6}\,(p|Z| + p^2|Z|^2)\bigr) = o(1)$. Replacing $d\mu_i$ by $d\mu$ in $H^{\ast}_i$ has uniform error $o(1)$ for fixed $\gamma$: the domain is a union of at most two intervals, and $D_y(t)$ is, as a function of $y$, nonnegative, increasing and bounded by $1/(2\sqrt\gamma)$, so integrating over its level sets uses only the uniform convergence of the counts in (2). By (3),

$$1 - C_3\sqrt\gamma - o(1) \ \le\ H^{\ast}_i(t) \ \le\ 1 + o(1)$$

with $C_3$ absolute: the deleted segment next to $t$ has bounded density and contributes $O(\sqrt\gamma)$ against $D_y(t)$, and the deleted neighbourhood of $U$ has length at most $3\gamma$, bounded $D_y(t)$ and $\mu$-mass $O(\sqrt\gamma)$.

*Conclusion.* All omitted contributions are nonnegative. Combining the two lower bounds with (5) and (8) gives

$$\frac{m}{5T} \ \le\ C_3\sqrt\gamma\, C_2\, \frac{m}{\lambda T} + \frac{C_1(3C)}{M} + o(1).$$

First choose $J_0$ so that the coefficient of $m/T$ on the right is at most $1/20$. Then choose $M$ so that the second term is at most $\eta/(40J_0)$. This contradicts $m/T \ge \eta/(2J_0)$. None of these choices depends on the covers, which proves Theorem 3.

## 5. Scope

- Theorems 1 and 2 hold for every cover with absolute constants and an absolute threshold. They concern covers of all nonnegative integers, as in the problem.
- Theorem 3 is a statement about each single cover that satisfies the condition. Its proof argues by contradiction with a sequence of covers whose limsup approaches $4/\pi$, with scales chosen after each cover, so it needs neither an attained minimum nor a common starting scale.
- A cover with finite limsup need not satisfy the concentration condition of Theorem 3. For $j \ge 3$ put $V = 4^j$, $Q = 2^j$ and $B_0 = V^2/2$, and take the block of elements $a$ with $B_0 \le a \le B_0 + 8VQ$ and $a \bmod Q \in \lbrace 0, 1, \dots, 7\rbrace$. Let $A$ be the union of these blocks over all $j \ge 3$ together with all nonnegative integers below $4^6$. (This example is not used in any proof above.)

  *It is a cover.* Let $V^2 \le k < 16V^2$ and choose $r \in \lbrace 0, \dots, 7\rbrace$ with $k - r \equiv 1 \pmod 8$. Then $k - r$ has a square root modulo $Q$: start with the root 1 modulo 8. Given an odd root $n$ modulo $2^b$ with $b \ge 3$, both $n$ and $n + 2^{b-1}$ are roots modulo $2^b$, and their squares differ by $2^b n + 2^{2b-2} \equiv 2^b \pmod{2^{b+1}}$, so one of them is a root modulo $2^{b+1}$. Let $n$ be the largest nonnegative integer in this root class with $n \le \sqrt{k - B_0}$. Since $\sqrt{k - B_0} \ge V/\sqrt 2 \ge Q$, such an $n$ exists and $\sqrt{k-B_0} - n < Q$. Then $a = k - n^2$ satisfies $0 \le a - B_0 = \bigl(\sqrt{k-B_0} - n\bigr)\bigl(\sqrt{k-B_0} + n\bigr) < 2Q\sqrt{16V^2} = 8VQ$ and $a \equiv r \pmod Q$. So the block for $j$ covers $[16^j, 16^{j+1})$, and these intervals together with the initial range cover all nonnegative integers.

  *Its limsup is finite.* Each block has at most $8(8V + 1)$ elements and starts at $V^2/2$, so $A(N) = O(\sqrt N)$.

  *It fails the condition.* Only blocks with $V \le \sqrt 2\, T$ meet $[0, T^2]$, and the blocks with $V \le T^{1/2}$ contain $O(T^{1/2})$ elements in total. For a larger block $Q > T^{1/4}$, so a union of at most $C T^\delta$ intervals of length $T^{1-\delta}$ meets it in at most $8CT^\delta\bigl(T^{1-\delta}/Q + 1\bigr) = O_C(T^{3/4})$ elements. There are $O(\log T)$ such blocks, so the union holds $o(T)$ elements, fewer than $\eta T$ for large $T$, for every fixed $\eta, C > 0$.
- A sufficient step towards a uniform gap would be a bound $E(N) \ge \alpha N$, with $\alpha > 0$ absolute, for every cover and arbitrarily large $N$ (by the Remark).
