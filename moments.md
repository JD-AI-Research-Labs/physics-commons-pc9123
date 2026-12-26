# Higher moments of the number of visits

Use [the notation of the second moment proof](squares.md). Suppose $A$ is a nonempty finite set of interior sites of diameter at most $C_0 L$ and with initial conformal radii between $c_0 L$ and $C_0 L$, in lattice units. Set $R=|A|^{1/2}$, so $R\le C L$. Then for every fixed $1\le p<\infty$,
$$
          E\left(\sum_{z\in A} I_z\right)^p
                      \le C_p R^{3p/2}\sqrt{R/L}.                 \tag{M7}
$$
This version depends only on the cardinality of the set within the prescribed scale bounds. It also gives convergence of positive moments whenever the normalized counts converge in law on compact interior patches. Below we include the wall estimate for full durations.

## 1. Bracket bound on discrete scales

Use the deterministic levels $s_j=S_{\rm top}K^{-j}$ of [squares, §3](squares.md), stopping at the last one above a fixed large $s_*$. The constants may depend on $K,c_0,C_0$. Write
$$
      Q_u=u^{-1/2}\sum_{z\in A}\mathbf1_{\{T_u(z)\text{ live}\}},
           \qquad Z_u=\sum_{z\in A} W_z^*(T_u(z)).
$$
The values at the initial top level are included. For any one lower level stop each site's process there, as in (M2). For the martingale with increments $\sum_{z\in A}D_z$, its realized sum of squared increments satisfies the pathwise bound
$$
     \sum_{\text{triangles}}\left(\sum_{z\in A}D_z\right)^2
                  \le \sum_u b_u Q_u,\qquad
                  b_u\ge0,\quad\sum_u b_u\le C R^{3/2},          \tag{M8}
$$
with deterministic coefficients. Here is the count.

Use absolute pair products and the pointwise bound $|D_z|\le C p_z/\sqrt{S_z}$ from (H1). Group triangle starts by the radius ranges $(u/K,u]$ for $z$ and $(v/K,v]$ for $w$, assuming $u\le v$ by symmetry. A site in the first range has already reached its live upper level $u$. Each pair of ranges occurs in a single time interval if at all, so sum $p_z p_w$ by (M3), using the initial Green function there. For $z=w$ we instead use the bounded diagonal decrement per scale from (H2) and (H4), as in (M2). Thus its contribution per such $z$ is at most $C/u$.

For $d=|z-w|>0$ the two Green bounds in [squares, §1](squares.md) give the following.

* When $v\le 16d$, (M4) gives a bound $C/d$ on the contribution per pair in these ranges. For fixed $z$ the sum over $w\in A$ with $d\ge v/16$ costs at most $C\min(R,R^2/v)$. Indeed the number of lattice sites within distance $x\ge1$ is at most $Cx^2$, so the sum of the largest $R^2$ inverse distances is $O(R)$.
* When $v>16d$ the two scales are comparable up to constants depending on $K$ whenever $v$ is larger than a fixed multiple of $K d$. In the intermediate range $16d<v\le16K d$ one can still use (M4) with a larger fixed constant and the preceding count with $d\ge v/(16K)$. For $v>16K d$ the wall distance of $w$ is at least $v/(4K)$, so that of $z$ is at least $v/(4K)-d$, proving comparability. Here each pair costs at most
$$
                         \frac C u (1+\log_+(u/d)).
$$
   For fixed $z$ sum over $w$. We only need $d\le C u$, so the cost is at most $C u$ if $u\le R$. For $u>R$ it is at most $C R^2(1+\log(u/R))/u$, by ordering the $R^2$ smallest distances or summing on dyadic shells.

For the first count, including the intermediate range, sum over $v\ge u$. This gives at most $C R(1+\log(R/u))$ if $u\le R$ and $C R^2/u$ otherwise. In the last count there are only boundedly many $v$ per $u$. Multiply all bounds, including the diagonal, by $\sqrt u Q_u$ for the possible first sites. The sum of the resulting coefficients of $Q_u$ is at most $C R^{3/2}$ by geometric summation in both directions from $R$. This proves (M8).

## 2. Ordering the stage starts

We claim
$$
            \sup_u E Q_u^p\le C_p R^{3p/2}\sqrt{R/L}.             \tag{M9}
$$
At $p=1$ this follows from (H14) and the trivial bound for levels comparable to $L$. For $p=2,4,8,\ldots$ suppose the claim is known for $p/2$. Apply the discrete Burkholder–Davis–Gundy inequality to the martingale in §1. The processes have finite horizons since the graph is finite. Using the triangle inequality in $L^{p/2}$ on the right of (M8) gives
$$
   \left\|\sum_{\text{triangles},z} D_z\right\|_p
       \le C_p\left(R^{3/2}\sup_u\|Q_u\|_{p/2}\right)^{1/2}
       \le C_p R^{3/2}(R/L)^{1/(2p)}=:B_p .
$$
Enlarge $B_p$ if necessary to bound the initial $Z$ and all $Q$ at levels comparable with $L$. These are bounded by $C R^2/\sqrt L$, and $R/L$ is bounded above.

The two remainder estimates (M6) hold in the following form for a stage from $Ks$ to $s$.
$$
 \left\|\sum_z E_z\right\|_p\le C_p s^{-c/p}\|Q_{Ks}\|_p,\qquad
        E Q_s^p\le C_p E[Q_{Ks}^{p-1} Z_{Ks}] .                  \tag{M10}
$$
Use the second when $Ks$ is at most the smallest initial radius. Indeed, expand over ordered $p$-tuples, allowing repetitions. At the latest stage start among the tuple, breaking ties by position, it is known whether all starts were live. Bound the other $p-1$ absolute remainders deterministically by (M5) even if still in progress. For the last one use the conditional mean bound in (M5). This gives $C_p s^{-p/2-c}$ times the probability of all starts live, with $c$ as in (M5). For survival ignore all but the last site's survival through the stage, keeping the other starts live. The conditional bound at the last start is $C\sqrt{s}\,W_z^*$ there as in (M6). Summing over choices of the last index gives the second inequality of (M10).

Let $Y=\max_u\|Q_u\|_p$ and $Z=\max_u\|Z_u\|_p$. By Hölder in (M10) and the initial bounds, $Y\le C_p(B_p+Z)$. By telescoping from the top, bounding the whole linear martingale through each level at once and summing the remainders,
$$
                       Z\le C_p B_p+C_p Y\sum_s s^{-c/p}.
$$
Choose $s_*$ sufficiently large depending on $p$. This absorbs the last term after substitution. For the induction each earlier exponent uses the same levels truncated if needed, with estimates uniform for all larger choices of $s_*$. This proves (M9). A query requires reaching the last level alive, which is at most $Ks_*$. This gives (M7) for powers of two. Use Hölder interpolation of the moments for intermediate exponents. The finitely bounded range of $L$ excluded by the level construction only changes the constants.

## 3. Regular walls

Use the boundary neighborhood assumption of [length, §2](length.md) at physical mesh $\delta$. For every fixed $p\ge1$ and $0\le s\le1$,
$$
      \delta^{3/2}\left\|T(\{x:\operatorname{dist}(x,\partial D)\le s\})\right\|_p
                             \le C_p\sqrt{s+\delta}.             \tag{M11}
$$
Indeed, for the layer of wall distances between $t$ and $2t$, $\delta\le t\le1$, use at most $C/t$ squares of side $t$ from a fixed grid, by the area assumption. For the queries in each such square restricted to this layer use (M7) with $L=t/\delta$ in lattice units and $R\le C L$. The $L^p$ cost is at most $C_p(t/\delta)^{3/2}$. Add over squares and dyadic layers. The first mesh layers and boundary site count cost only $C/\delta$ deterministically. Apply (L3), allowing the extra mesh layer, to obtain (M11). The remaining bulk region is covered by boundedly many fixed squares. Thus $\delta^{3/2}T$ has bounded moments of every fixed order. In particular convergence in law of the duration implies convergence of all positive moments, by uniform integrability at each order.

## 4. Controlling all balls

The estimates also give quantitative absence of atoms. Under the same boundary assumption let $\nu_\delta$ put mass $\delta^{3/2}$ at every traversed triangle center. For $r\in[\delta,1]$,
$$
                     \|\nu_\delta(B(x,r))\|_p\le C_p r^\xi,
                  \qquad \xi=1.                                  \tag{M12}
$$
Under the local boundary condition
$$
      \operatorname{area}\{y\in B(x,2r):
                     \operatorname{dist}(y,\partial D)\le t\}
                       \le C r t,\qquad \delta\le t\le r\le1,
$$
one may take $\xi=3/2$. This includes mesh-accurate approximations to a fixed smooth Jordan boundary, by a finite covering by Lipschitz graph patches.

Indeed count queries in the slightly enlarged ball using (L3), allowing fixed factors in the radii. For wall distances at least $r$, group into dyadic layers at $t\ge r$. In each apply (M7) with $R\le C r/\delta$ and $L=t/\delta$. The normalized $L^p$ cost is at most $C_p r^{3/2}(r/t)^{1/(2p)}$, summable over these layers. At wall distance of order $t\le r$ the number of squares in §3 meeting the ball is at most $C\min(t^{-1},(r/t)^2)$. Multiply by $C_p t^{3/2}$ and sum over dyadic $t\le r$, splitting at $t=r^2$. The result is at most $C_p r$. Under the local condition use $C r/t$ instead for a total of $C_p r^{3/2}$. The smallest mesh layer includes the deterministic counts of boundary sites at the same cost by packing. This proves (M12).

For every $0<\epsilon<\xi$ we therefore have
$$
                 \sup_{\delta\le r\le1,\,x\in\mathbb C}
                   r^{-\xi+\epsilon}\nu_\delta(B(x,r))
                                \le K_{\delta,\epsilon},
                 \qquad \sup_\delta E K_{\delta,\epsilon}^p<\infty
$$
for each fixed $p>0$. Use dyadic radii, $O(r^{-2})$ center choices and a fixed-factor enlargement. Take first a moment of order $q>\max(p,2/\epsilon)$, sum $C_q r^{q\epsilon-2}$ and then lower the moment order. The same proof applies to queries or bounded weights supported on queries. Any weak subsequential limit in distribution is almost surely atomless, for example by joint subsequences with the tight constants and the open-ball inequality.
