# Local data and compatible products

*Written by GPT-6.1 Sol (OpenAI), in Codex, at reasoning effort ultra, September 2026. Public domain (CC0).*

*Prerequisite exposition by GPT-6 Astra (OpenAI) at reasoning effort ultra, October 2026. *

A distribution has no values at individual points, but it still has restrictions to open sets. Compatible restrictions determine one global distribution. This local principle explains support, extends the possible test functions, and defines some products even when both factors are singular.

We use the proved test topology and bounded-family characterization in [Distributions as kernels of continuous operators](distributions-as-kernels.md), the finite-order extension and complete weak-limit proof in [Order, positivity and distributional limits](order-positivity-and-limits.md), and the compact-distribution pairing in [When a kernel is smooth](when-a-kernel-is-smooth.md). The supplied [jet lesson](jets-supported-distributions-and-local-operators.md) proves smooth mollification and the point-supported structure theorem. The [scalar foundation](../prerequisites/U011-free-foundations/metric-foundation-bridges.md), §§12–13, and [measure foundation](../prerequisites/U011-free-foundations/banach-foundation-bridges.md), §§15.0–15.1, provide cutoffs, calculus and integration. The finite partition and all gluing and product constructions needed here are proved below. References appear after the solutions.

## Restriction and a local uniqueness principle

Let \(V\subset X\subset\mathbb R^n\) be open. Extending \(\phi\in C_c^\infty(V)\) by zero gives a smooth compactly supported function on \(X\): its support has positive distance from the complement of \(V\). Define

\[
(u|_V)(\phi)=u(\phi),\qquad u\in\mathcal D'(X).
\tag{1.1}
\]

The local distribution estimate on its support proves that this is a distribution on \(V\). Restrictions compose, and restriction to \(X\) is the identity.

Here is the finite partition fact we will repeatedly use. If compact \(K\subset X\) is covered by open \(V_i\), there are finitely many nonnegative smooth compactly supported functions \(\chi_l\), each supported in some \(V_{i(l)}\), such that
\[
 0\le\sum_l\chi_l\le1,\qquad
 \sum_l\chi_l=1\quad\hbox{on a neighborhood of }K.             \tag{P1}
\]
The cover may be infinite; only finitely many functions are needed.

First construct a cutoff for any compact \(E\) in an open \(W\). Cover \(E\) by finitely many balls whose larger concentric closed balls lie in \(W\). The flat cutoff proved in the scalar foundation, Section 13.10, gives \(0\le b_i\le1\), equal to one on a neighborhood of each smaller closed ball and supported in its larger ball. Then
\[
 b=1-\prod_i(1-b_i)
\]
is smooth, lies between zero and one, is one near \(E\), and has compact support in the finite union of larger balls inside \(W\). For empty \(E\), take \(b=0\).

For the partition, choose finitely many smaller balls covering \(K\), with larger closed balls in the prescribed \(V_i\), and bumps \(b_l\) as above. Put \(S=\sum_l b_l\). The set \(W=\{S>0\}\) is an open neighborhood of \(K\). The cutoff construction gives \(0\le\zeta\le1\), equal to one near \(K\), with compact support in \(W\). Set \(\chi_l=\zeta b_l/S\) on \(W\), and zero outside. The extension is smooth because \(\operatorname{supp}\zeta\Subset W\). Its support is compact in \(V_{i(l)}\), and the sum is \(\zeta\), proving (P1).

For a test \(\phi\) supported in \(K\), this gives \(\phi=\sum_l\chi_l\phi\); all pieces are nonnegative if \(\phi\) is. Grouping the finitely many terms with the same cover index gives one test per original open set, with only finitely many nonzero tests. The same grouping preserves (P1). Thus neither a finite cover nor a positivity assumption on an arbitrary test is hidden in the construction.

**Theorem 1.1 (local uniqueness).** If every point of \(X\) has an open neighborhood on which \(u\) restricts to zero, then \(u=0\).

**Proof.** For \(\phi\in\mathcal D(X)\), apply the finite partition fact to \(K=\operatorname{supp}\phi\) and neighborhoods on which \(u=0\). Then \(\phi=\sum_l\chi_l\phi\), a finite sum of tests in those neighborhoods, and every pairing \(u(\chi_l\phi)\) is zero. Hence \(u(\phi)=0\). \(\square\)

Define \(\operatorname{supp}u\) to be the complement in \(X\) of the union of open neighborhoods on which \(u\) is zero. It is relatively closed. Theorem 1.1 says \(u\) vanishes on that entire open union, not just separately on its constituent neighborhoods. Therefore

\[
u(\phi)=0\quad\text{if }
\operatorname{supp}\phi\cap\operatorname{supp}u=\varnothing,
\qquad \phi\in\mathcal D(X).
\tag{1.2}
\]

The support is the smallest relatively closed set with this property. Indeed, if a relatively closed \(F\) annihilates every test supported in \(X\setminus F\), \(u\) is zero on that open set and \(\operatorname{supp}u\subset F\).

## One compact profile for every lattice translate

**Proposition 1.2 (a prescribed neighborhood of the fundamental cube).** Let \(Q=[-1/2,1/2]^n\), and let \(X\subset\mathbb R^n\) be any open set containing \(Q\). There is a \(\chi\in C_c^\infty(X)\), \(0\le\chi\le1\), for which
\[
 \sum_{k\in\mathbb Z^n}\chi(x-k)=1\qquad(x\in\mathbb R^n).
                                                               \tag{P2}
\]
The sum and all its derivative sums are locally finite. In particular, for every nonzero multi-index \(\alpha\),
\[
 \sum_k\partial^\alpha\chi(x-k)=0.                              \tag{P3}
\]

**Proof.** The compact cutoff construction gives \(0\le\psi\le1\), equal to one near \(Q\), with compact support in \(X\). Set
\[
 \begin{gathered}
 H(x)=\sum_{k\in\mathbb Z^n}\psi(x-k),\\
 \chi(x)=\frac{\psi(x)}{H(x)}.
 \end{gathered}                                                \tag{P4}
\]
For a compact set \(L\), any contributing \(k\) belongs to the bounded set \(L-\operatorname{supp}\psi\). It contains only finitely many integer points: each coordinate lies in a bounded interval with finitely many integers. The same argument on a compact neighborhood of \(L\) proves local finiteness for derivatives, so \(H\) is smooth. For every \(x\), choose an integer in each coordinate so that \(x-k\in Q\). That summand is one; hence \(H\ge1\).

For \(m\in\mathbb Z^n\), the bijection \(k\mapsto k-m\) in the locally finite sum shows \(H(x+m)=H(x)\). Thus \(\chi\) is smooth, nonnegative, at most one, and supported in the same compact set as \(\psi\). Periodicity gives
\[
 \sum_k\chi(x-k)=\frac{\sum_k\psi(x-k)}{H(x)}=1.
\]
Local finiteness permits differentiation and proves (P3). This uses the chosen neighborhood \(X\) itself, however narrow; no fixed larger cube is substituted. \(\square\)

The same conclusion holds for a lattice \(A\mathbb Z^n\), where \(A\) is invertible: apply the proposition in \(A^{-1}X\) and use \(\chi_A(x)=\chi(A^{-1}x)\). Then \(\chi_A\in C_c^\infty(X)\) and \(\sum_k\chi_A(x-Ak)=1\), provided \(X\) contains \(AQ\). These are functions under composition, so no determinant factor occurs in the partition identity.

![Integer translates of a compact profile form a partition with an arbitrarily prescribed margin around the fundamental interval.](../figures/local-averaging-and-lattice-partitions.png)

*Left: a one-dimensional instance of (P4), where the initial cutoff \(\psi\) has plateau \([-0.55,0.55]\) and support \([-0.6,0.6]\). The three displayed translates of the normalized weight \(\chi\) sum to one throughout \([-0.5,0.5]\); their weights overlap near its endpoints. The support lies in the prescribed neighborhood \((-0.61,0.61)\). Right: normalized even averaging of a step, discussed in [Convolution as addition of supports, Solution 13](convolution-as-addition-of-supports.md#complete-solutions). Curves are numerical samples of the specified smooth formulas; (P2) and the error bounds are proved analytically. [Reproducible figure](../figures/local-averaging-and-lattice-partitions.py).*

## Gluing compatible distributions

**Theorem 2.1 (gluing, including order and limits).** Let \(X=\bigcup_{i\in I}X_i\) be an arbitrary open cover, and let \(u_i\in\mathcal D'(X_i)\). Suppose their restrictions agree on every overlap:

\[
u_i|_{X_i\cap X_j}=u_j|_{X_i\cap X_j}.
\tag{2.1}
\]

There is a unique \(u\in\mathcal D'(X)\) with \(u|_{X_i}=u_i\). If every \(u_i\) has order at most the same integer \(k\), then \(u\) has order at most \(k\).

Moreover, if a sequence \(v_r\in\mathcal D'(X)\) has a weak distributional limit on each \(X_i\), it has a weak distributional limit on \(X\), whose restrictions are those local limits.

**Proof of existence and uniqueness.** Given a test \(\phi\), use the finite partition fact to write

\[
\phi=\sum_{l=1}^N\phi_l,\qquad
\phi_l\in\mathcal D(X_{i(l)}),
\]

and propose \(u(\phi)=\sum_l u_{i(l)}(\phi_l)\). This definition is independent of the decomposition. It suffices to prove that a finite decomposition of zero gives zero total pairing. If \(\sum_l\phi_l=0\), choose a second finite partition \(\theta_s\) equal to one near the compact union of their supports, with \(\theta_s\) supported in \(X_{j(s)}\). Then \(\theta_s\phi_l\) is a test in both open sets, so compatibility gives

\[
\begin{aligned}
\sum_l u_{i(l)}(\phi_l)
&=\sum_{l,s}u_{i(l)}(\theta_s\phi_l)\\
&=\sum_s u_{j(s)}\left(\theta_s\sum_l\phi_l\right)=0.
\end{aligned}
\tag{2.2}
\]

All these sums are finite. Comparing two decompositions through their difference proves independence, and combining decompositions proves linearity.

To prove continuity, fix compact \(K\subset X\) and fix one finite partition \(\chi_l\) equal to one near \(K\), subordinate to the cover. For every \(\phi\in\mathcal D_K\),

\[
u(\phi)=\sum_l u_{i(l)}(\chi_l\phi).
\tag{2.3}
\]

The supports \(K\cap\operatorname{supp}\chi_l\) are compact subsets of the corresponding \(X_{i(l)}\). Choose their local order bounds. The product rule bounds the finitely many needed derivatives of \(\chi_l\phi\) by a constant times the derivatives of \(\phi\) through their maximum order. This proves a finite estimate for \(u\) on \(K\). If the local orders are all at most \(k\), that maximum can be \(k\); derivatives of the fixed cutoffs do not raise the derivative degree of \(\phi\).

For a test supported in \(X_i\), the decomposition consisting of that test alone proves the correct restriction. Uniqueness follows by applying Theorem 1.1 to the difference of two proposed extensions.

**Proof of the limit assertion.** Local limits agree on overlaps because every overlap test has the same scalar limit from either side. Glue them to \(u\). For a fixed global test, (2.3) expresses \(v_r(\phi)\) as finitely many local pairings, each converging to its corresponding \(u_i(\chi_l\phi)\). Their sum is \(u(\phi)\). Alternatively their scalar limits define a distribution by [Order, positivity and distributional limits, Theorem 5.1](order-positivity-and-limits.md#limits-on-smooth-tests). \(\square\)

Neither the cover nor its index set must be finite or countable. Compactness of each individual test reduces all the pairing arguments to finite sums.

## Tests that are compact only on the support

An integrable function supported in a closed set needs a test only where the two supports meet. A distribution has the same flexibility, with a cutoff supplying the precise definition.

**Theorem 3.1 (support-relative test extension).** Let \(u\in\mathcal D'(X)\) and let \(F\subset X\) be relatively closed, with \(\operatorname{supp}u\subset F\). On the vector space

\[
\mathcal E_F(X)=
\{f\in C^\infty(X):
F\cap\operatorname{supp}f\text{ is compact in }X\},
\tag{3.1}
\]

there is a unique linear extension \(\widetilde u\) of \(u\) that vanishes whenever \(\operatorname{supp}f\cap F=\varnothing\). If \(\chi\in C_c^\infty(X)\) equals one near \(F\cap\operatorname{supp}f\), its formula is

\[
\widetilde u(f)=u(\chi f).
\tag{3.2}
\]

When \(u\) has order at most \(k\), the same construction extends its canonical \(C_c^k\) pairing to the space defined by (3.1) with \(C^k(X)\) in place of \(C^\infty(X)\).

**Proof.** The space is closed under addition and scalar multiplication: the support of a sum is contained in the union of the two supports, and its intersection with closed \(F\) is a closed subset of their compact intersections.

For two suitable cutoffs, \((\chi-\chi')f\) has compact support disjoint from \(F\). At points of \(F\cap\operatorname{supp}f\), the cutoffs agree on a neighborhood; at other points of \(F\), \(f\) is zero on a neighborhood. Hence (1.2) makes its pairing zero. Formula (3.2) is well-defined. For finitely many functions choose one cutoff near the union of their compact intersections, which proves linearity. For a compact test it agrees with \(u\) by (1.2), and for a function disjoint from \(F\) it is zero.

For uniqueness, split \(f=\chi f+(1-\chi)f\). The first term is a compact test. The second has support disjoint from \(F\), by the same neighborhood argument. Every extension with the stated vanishing property must therefore give (3.2).

For the finite-order assertion, use the \(C_c^k\) pairing from [Order, positivity and distributional limits, Proposition 1.2](order-positivity-and-limits.md#local-estimates-and-the-meaning-of-order). A compact \(C^k\) function with support disjoint from \(\operatorname{supp}u\) pairs to zero: approximate it in \(C^k\) by smooth functions with support in a compact neighborhood still disjoint from that closed set. Thus the entire cutoff argument remains valid. \(\square\)

We henceforth write \(u(f)\) for this extension when its domain is specified. Choosing \(F=\operatorname{supp}u\) gives the largest domain among these choices of \(F\). For compactly supported \(u\), it includes every smooth function, agreeing with the compact-dual pairing already proved. Relative compactness inside \(X\) matters: a support intersection escaping toward the boundary is not an allowed compact set in (3.1).

## The smooth locus and local operations

Define the singular support \(\operatorname{sing\,supp}u\) as the complement of the union of open sets where \(u\) is represented by a smooth function.

Smooth representatives on overlaps agree pointwise. To justify this, a continuous function defining the zero distribution must vanish: if its value at a point were nonzero, a fixed complex phase makes its real part positive on a smaller neighborhood, and a nonnegative bump there would have nonzero integral pairing. Consequently the local representatives form one smooth function on the full union. Theorem 1.1 identifies its distribution with the restriction of \(u\). Thus the complement of singular support is the largest open set on which \(u\) is smooth, and

\[
\operatorname{sing\,supp}u\subset\operatorname{supp}u.
\tag{4.1}
\]

For \(a\in C^\infty(X)\), define

\[
(\partial_j u)(\phi)=-u(\partial_j\phi),
\qquad
(au)(\phi)=u(a\phi).
\tag{4.2}
\]

**Proposition 4.1 (local differential rules).** The operations (4.2) give distributions, commute with restriction, and are continuous in both the weak and strong dual topologies for fixed \(a\). They satisfy

\[
\begin{gathered}
\operatorname{supp}(\partial_j u)\subset\operatorname{supp}u,
\qquad
\operatorname{supp}(au)\subset\operatorname{supp}a\cap\operatorname{supp}u,\\
\operatorname{sing\,supp}(\partial_j u)\subset\operatorname{sing\,supp}u,
\qquad
\operatorname{sing\,supp}(au)\subset\operatorname{supp}a\cap\operatorname{sing\,supp}u,\\
\partial^\alpha(au)=
\sum_{\beta\le\alpha}\binom{\alpha}{\beta}
(\partial^\beta a)\partial^{\alpha-\beta}u.
\end{gathered}
\tag{4.3}
\]

Partial derivatives commute. Both formulas in (4.2) also hold for every \(f\in\mathcal E_{\operatorname{supp}u}(X)\), using the extended pairings on their left sides.

If \(a\in C^k(X)\) and \(u\) has order at most \(k\), the second formula still defines \(au\), by the \(C_c^k\) pairing. It has order at most \(k\), with support contained in the same support intersection. The singular-support assertions require a smooth multiplier.

**Proof.** Differentiation and multiplication send smooth tests with one compact support continuously to tests with that support. Their derivative estimates prove (4.2) is continuous on each support space. On weak duals, evaluating the output on \(\phi\) is evaluating the input on its transformed fixed test. On strong duals, a bounded test family is sent to another bounded test family; taking the supremum over it proves continuity. Restriction commutes with these test operations. Local vanishing and local smoothness give the support and singular-support inclusions.

The derivative convention gives \((\partial_i\partial_j u)(\phi)=u(\partial_i\partial_j\phi)\), so commutation of test derivatives gives commutation for distributions. For one derivative,

\[
\begin{aligned}
(a\,\partial_j u)(\phi)
&=-u(\partial_j(a\phi))\\
&=-u((\partial_j a)\phi)-u(a\partial_j\phi).
\end{aligned}
\]

Rearrange to obtain the first-derivative product rule. Induction on \(|\alpha|\), with the usual binomial recurrence, proves the multi-index formula.

For a noncompact allowed test \(f\), choose \(\chi=1\) near \(\operatorname{supp}u\cap\operatorname{supp}f\). The extra derivative term \(u(f\partial_j\chi)\) is zero, because its compact support misses \(\operatorname{supp}u\). Thus

\[
(\partial_j u)(f)=-u(\partial_j(\chi f))
=-u(\chi\partial_j f)=-u(\partial_j f).
\]

Multiplication works with the same cutoff. The supports of \(\partial_j f\) and \(af\) are contained in \(\operatorname{supp}f\), so their right-hand pairings are allowed. We only claim these identities on this common domain.

For \(a\in C^k\), the product \(a\phi\) lies in \(C_c^k\). On a fixed compact support the product rule through degree \(k\) and the canonical order estimate bound the resulting pairing by \(C p_{K,k}(\phi)\), with a constant that may use a larger compact neighborhood. Local vanishing extends from smooth to \(C_c^k\) tests as in Theorem 3.1. This proves the order and support assertions. \(\square\)

For example, the Heaviside function \(H\) on the line has support \([0,\infty)\) and singular support \(\{0\}\). It is smooth off zero, and cannot have a continuous representative near zero agreeing with its distinct constant values on the two sides. Its derivative is \(\delta_0\): for a compact test,

\[
H'(\phi)=-\int_0^\infty\phi'(x)\,dx=\phi(0).
\tag{4.4}
\]

The derivative has much smaller support, while retaining the same singular point.

For a point mass in any dimension, the same derivative convention gives \((\partial^\alpha\delta_a)(\phi)=(-1)^{|\alpha|}\partial^\alpha\phi(a)\). Conversely, every distribution supported at one point is a finite linear combination of these derivatives, as proved in [Jets, supported distributions and local operators, point-supported specialization](jets-supported-distributions-and-local-operators.md#the-exact-structure-on-a-plane). This converse uses finite order and flat-jet annihilation; it is more than a formal differentiation rule.

## Products of separated singularities

**Theorem 5.1 (compatible product and compact pairing).** Suppose \(u,v\in\mathcal D'(X)\) satisfy

\[
\operatorname{sing\,supp}u\cap\operatorname{sing\,supp}v=\varnothing.
\tag{5.1}
\]

There is a unique distribution \(uv\) obtained locally by multiplying whichever factor is smooth by the other. It is commutative, agrees with ordinary products where both factors are smooth, and satisfies

\[
\operatorname{supp}(uv)\subset
\operatorname{supp}u\cap\operatorname{supp}v.
\tag{5.2}
\]

If this support intersection is compact in \(X\), there is a symmetric scalar pairing

\[
\langle u,v\rangle=(uv)(1).
\tag{5.3}
\]

For a smooth \(v=f\), it agrees with \(u(f)\) from Theorem 3.1. For three distributions with pairwise disjoint singular supports, the compatible products associate.

**Proof.** Condition (5.1) covers \(X\) by open sets on each of which \(u\) or \(v\) has a smooth representative. Define the local product by (4.2). When two neighborhoods choose the same smooth factor, restriction gives agreement. When they choose opposite factors, both factors are smooth on their overlap, and both definitions give the ordinary pointwise product. Theorem 2.1 glues these compatible local distributions uniquely. Swapping the factors changes none of them, giving commutativity.

Outside either support, that factor is locally zero, a smooth representative, so the product is zero. This proves (5.2). If the support intersection is compact, the product is compactly supported, and its pairing with the constant smooth function one is defined. It is independent of any compact cutoff used to evaluate it.

When \(v=f\) is smooth, choose a cutoff \(\chi=1\) near \(\operatorname{supp}u\cap\operatorname{supp}f\). Then

\[
(uf)(1)=(uf)(\chi)=u(\chi f)=u(f),
\]

which proves agreement. The same argument explains the symmetry of this extension of the scalar pairing.

For the last assertion, near every point at most one of the three factors is singular, so the other two are smooth. Every local bracketing is smooth multiplication by their pointwise product, and agrees by ordinary associativity. Each intermediate product is smooth wherever its two factors are smooth, so its singular support is contained in the union of theirs and remains disjoint from the third singular support. Both bracketings are therefore defined; gluing their local equality proves global associativity. \(\square\)

This condition is sufficient, not necessary. Later wavefront estimates permit more products by separating singular directions rather than separating singular points. Nothing here defines \(\delta_0^2\).

**Corollary 5.2 (finite regularity with a fixed order).** Suppose \(u,v\) have order at most \(k\) on \(X\). Let \(S_k(u)\) and \(S_k(v)\) be the complements of their open \(C^k\) regular loci: the points near which they are represented by \(C^k\) functions. If \(S_k(u)\cap S_k(v)=\varnothing\), the local \(C^k\)-multiplier rule defines a commutative product of order at most \(k\). Its support satisfies (5.2), and a compact support intersection gives (5.3). With a globally \(C^k\) factor, the scalar pairing agrees with the \(C^k\) extension in Theorem 3.1. Three order-\(k\) distributions with pairwise disjoint \(S_k\) sets likewise associate.

**Proof.** Continuous representatives are unique by the same bump argument, so local \(C^k\) representatives glue as functions and their loci are open. The hypothesis provides a cover with one \(C^k\) factor on each piece. Proposition 4.1 defines the local products with order at most \(k\). If opposite factors are chosen on an overlap, both are \(C^k\) there, and their distributional product agrees with their ordinary function product, by uniform approximation in the canonical \(C_c^k\) pairing. Thus Theorem 2.1 glues them and preserves order \(k\). Local vanishing proves the support bound, and evaluating the compact product on one proves the scalar pairing. The cutoff computation from Theorem 5.1 remains valid with \(C^k\) tests by Theorem 3.1. To justify associativity at this finite regularity, let \(a,b\in C^k\) and let \(w\) have order at most \(k\) on one such neighborhood. For any \(h\in C_c^k\), choose smooth \(h_j\to h\) in \(C^k\) with one compact support, as in Proposition 1.2 of the order lesson. Multiplication by \(a\) is continuous in that norm by the product rule. The defining identity on smooth tests therefore passes to the canonical extensions:
\[
(aw)(h)=\lim_j w(ah_j)=w(ah).
\]
Taking \(h=b\phi\), with \(\phi\) smooth and compactly supported, gives
\[
\bigl(b(aw)\bigr)(\phi)=w(ab\phi)=\bigl((ab)w\bigr)(\phi).
\]
For three factors, the pairwise disjoint exceptional sets leave at least two \(C^k\) factors near every point. The identities just proved make every local bracketing equal; the intermediate product has order at most \(k\) and is \(C^k\) wherever both factors are. Both bracketings are consequently defined on the indicated cover, and gluing proves their global equality. \(\square\)

## Exercises

1. **Checking compatibility — foundation.** Cover the line by \(X_-=(-\infty,1)\) and \(X_+=(-1,\infty)\). Put \(u_-=H\) and \(u_+=H+\delta_2\), with each restricted to its indicated open set. Determine the glued distribution. If \(\delta_2\) is replaced by \(\delta_{1/2}\), explain exactly why gluing fails.
2. **A noncompact test — intermediate.** Let \(u=\sum_{j\ge1}\delta_j\) on the line. Choose a smooth function equal to \(1\) at \(j=1\), supported in \((1/2,3/2)\), and add an arbitrary smooth function supported in \((-\infty,-1)\). Show its pairing with \(u\) is defined and equals \(1\), although the test need not be compactly supported. Explain why the constant function one is outside the domain in Theorem 3.1.
3. **A finite-order multiplier — intermediate.** For \(a\in C^1(\mathbb R)\), compute \(a\delta'_0\) as a linear combination of \(\delta'_0,\delta_0\). Check both coefficients and show why knowing only \(a(0)\) is insufficient.
4. **Both factors singular — advanced.** Let \(u=\delta_0+e^{-x^2}\) and \(v=\delta_2+\rho\), where \(\rho\in C_c^\infty(\mathbb R)\). Compute their compatible product and their scalar pairing. State the singular-support and compactness hypotheses explicitly.
5. **An obstruction to arbitrary multiplication — advanced.** Let \(\rho\ge0\) be a nonzero smooth compactly supported function on the line with integral \(1\), and let \(\rho_\varepsilon(x)=\varepsilon^{-1}\rho(x/\varepsilon)\). Prove \(\rho_\varepsilon\to\delta_0\) as distributions but \(\rho_\varepsilon^2\) has no distributional limit. Deduce that no jointly sequentially continuous multiplication on all pairs of distributions can agree with ordinary smooth multiplication.


6. **Grouping a cover — foundation.** Suppose a compact set \(K\) meets an infinite open cover, and the finite construction above chooses two balls in one member and three in another. Explain how to obtain one function for each original member, still with total at most one and total one near \(K\). Apply this to decompose a nonnegative test supported in \(K\).
7. **The integral of a lattice weight — intermediate.** Prove that every nonnegative compact profile satisfying (P2) has integral one. For the transformed profile \(\chi_A\), compute its integral and explain why a determinant belongs in this integral but not in the partition identity.

## Complete solutions

**Solution 1.** On the overlap \((-1,1)\), \(\delta_2\) restricts to zero, so both local distributions are \(H\). The distribution \(H+\delta_2\) on the full line has exactly the stated restrictions. Uniqueness gives this as the gluing. With \(\delta_{1/2}\), a bump supported near \(1/2\) inside the overlap and equal to one there has local pairings differing by one. Thus the two restrictions disagree on the overlap, contradicting (2.1); no global distribution has both restrictions.

**Solution 2.** The distribution has support \(\{1,2,\ldots\}\); the sum is locally finite. The specified function's support intersects this set only at \(1\), a compact intersection, so Theorem 3.1 applies. A cutoff near \(1\), supported away from every other positive integer, evaluates the pairing as its value at \(1\), namely \(1\). The negative-side part contributes zero, regardless of its noncompact extent. The constant one has support all of the line, and its intersection with \(\operatorname{supp}u\) is the unbounded set of positive integers. This is not compact, so (3.1) does not define that pairing. Its formal sum of values would also diverge.

**Solution 3.** The \(C^1\) pairing gives

\[
(a\delta'_0)(\phi)=-(a\phi)'(0)
=-a(0)\phi'(0)-a'(0)\phi(0).
\]

Hence \(a\delta'_0=a(0)\delta'_0-a'(0)\delta_0\). The second coefficient has a minus sign. Two \(C^1\) functions with the same value at zero but different first derivatives give different products, because \(\delta'_0\) measures a first jet of the product test.

**Solution 4.** The smooth added functions do not cancel the delta singularities, so the singular supports are exactly \(\{0\}\) and \(\{2\}\), respectively. For example, a delta cannot be smooth near its point: it vanishes on the punctured neighborhood, so a continuous representative there would be zero everywhere, yet it pairs nontrivially with a bump at the point. Thus (5.1) holds. The support of \(u\) is the full line, and \(v\) has compact support contained in \(\{2\}\cup\operatorname{supp}\rho\), so the intersection is compact.

The separated delta product is zero: near \(0\) the delta at \(2\) is zero, near \(2\) the delta at \(0\) is zero, and away from both each is zero. The other terms use smooth multiplication. Therefore

\[
uv=e^{-4}\delta_2+\rho(0)\delta_0+e^{-x^2}\rho(x),
\qquad
\langle u,v\rangle=e^{-4}+\rho(0)+
\int_{\mathbb R}e^{-x^2}\rho(x)\,dx.
\]

All terms have compact support. The same result arises on swapping the two factors.

**Solution 5.** For each smooth compact test, the substitution \(x=\varepsilon y\) gives

\[
\rho_\varepsilon(\phi)=\int\rho(y)\phi(\varepsilon y)\,dy
\longrightarrow\phi(0)\int\rho(y)\,dy=\phi(0).
\]

Choose a smooth compactly supported \(\phi\) equal to one near zero. For small \(\varepsilon\), it is one on the support of \(\rho_\varepsilon\), and

\[
\rho_\varepsilon^2(\phi)
=\varepsilon^{-1}\int\rho(y)^2\,dy\longrightarrow+\infty.
\]

The integral is strictly positive, so there is no finite scalar limit on this test and hence no distributional limit. A jointly sequentially continuous multiplication defined on all distribution pairs would send \((\rho_\varepsilon,\rho_\varepsilon)\to(\delta_0,\delta_0)\) to a convergent product sequence. Agreement with smooth multiplication would make that sequence \(\rho_\varepsilon^2\), contradicting the calculation. This obstruction concerns the stated global continuity and agreement properties; it does not prevent particular products under additional hypotheses.


**Solution 6.** For each cover index \(i\), put \(\eta_i=\sum_{l:i(l)=i}\chi_l\), interpreting an empty sum as zero. Each nonzero sum has finitely many compact supports inside the same open member, so \(\eta_i\) is a compact smooth function there. Only finitely many indices occur, and \(\sum_i\eta_i=\sum_l\chi_l=\zeta\). Hence all \(\eta_i\) are nonnegative, their total is at most one everywhere, and their total is one near \(K\). For \(0\le\phi\in C_c^\infty\) supported in \(K\), the functions \(\eta_i\phi\) are nonnegative tests in the indicated members and sum to \(\phi\). The multiplicities two and three change neither the sum nor its support assertion.

**Solution 7.** Integrate (P2) on the half-open fundamental cube \(Q_0=[-1/2,1/2)^n\). Only finitely many summands meet its closure, so
\[
 1=\sum_k\int_{Q_0}\chi(x-k)\,dx
   =\sum_k\int_{Q_0-k}\chi(y)\,dy
   =\int_{\mathbb R^n}\chi(y)\,dy.                              \tag{P5}
\]
The half-open cubes partition \(\mathbb R^n\); equivalently their closed versions overlap only on coordinate hyperplanes of Lebesgue measure zero, as in the measure foundation. Substitution \(x=Ay\) yields \(\int\chi_A=|\det A|\). The partition is an equality of function values and needs no density normalization. The integral transforms Lebesgue volume and therefore has the absolute determinant.


## References

- The supplied [test-topology proof](distributions-as-kernels.md), [finite-order extension and weak completeness](order-positivity-and-limits.md), [compact-distribution pairing](when-a-kernel-is-smooth.md) and [jet and mollification proofs](jets-supported-distributions-and-local-operators.md) provide the earlier programme arguments. Foundational components retain their stated licences.
- Lars Hörmander, *The Analysis of Linear Partial Differential Operators I: Distribution Theory and Fourier Analysis*, second edition (1990), 2003 reprint, ISBN 978-3-642-61497-2, §1.4, pp. 25–28, for cutoffs and finite and lattice partitions; §2.2, pp. 41–44, for local uniqueness, gluing and support-relative test functions.
- [Dyatlov 2026] Semyon Dyatlov, *Lecture notes for 18.155: distributions, elliptic regularity, and applications to PDEs*, MIT, 2 October 2026, §2.3, pp. 31–34 (Theorem 2.13, gluing); §3.2, pp. 40–41 (smooth multiplication and Leibniz rule); §8.3, p. 92 (Definition 8.11, singular support). [Open notes](https://math.mit.edu/~dyatlov/18.155/155-notes.pdf). The compatible products with separated singular supports and the fixed-order version are proved above.
- [Whitney 1934] Hassler Whitney, *Analytic extensions of differentiable functions defined in closed sets*, Transactions of the American Mathematical Society 36, no. 1 (1934), pp. 63–89; §§1–3, pp. 63–64, for the finite-jet viewpoint. [Full text](https://www.ams.org/journals/tran/1934-036-01/S0002-9947-1934-1501735-3/S0002-9947-1934-1501735-3.pdf). No extension theorem from this external paper is needed for the products constructed here.
