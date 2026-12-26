# Interruptions among finitely many sites

This extends [the pair bound](pair.md), using its estimates (P2)–(P5) and the component test of §4 there. We work in lattice units. Let $n\ge 1$ be fixed and let $x_1,\ldots,x_n$ be distinct interior sites of a marked polygon. Put
$$
 D_*=\min\left(\min_i d_{x_i},\ \min_{i<j}|x_i-x_j|\right),
$$
where $d_x$ is distance to the nearest wall vertex. Omit the second minimum for $n=1$. Let $B$ be the event of testing all the sites. For constants depending on $n$ only,
$$
                     \Pr(B)\le C_n D_*^{-n/2}.                    \tag{S1}
$$
In the event $B$ let $d_{i|j}$ be the wall distance of $x_i$ just before the query of $x_j$. For $0<u<1$ we have also
$$
 \Pr\big(B,\ x_j\text{ tested before } x_i,\ d_{i|j}\le uD_*\big)
                     \le C_n D_*^{-n/2}u^{c_n},\quad c_n>0.        \tag{S2}
$$
The role of (S2) is to control the singular behavior of the conditional law in the polygon at the first successful test. No bound uniform in $n$ is needed.

## 1. Records including the test

Choose $H=D_* /(10^6 A)$ as in [pair §4](pair.md), with $A$ the constant of (P2). Take the levels $r_i=H2^{-i}$ down to $s_*\le r_N<2s_*$ with $s_*$ a sufficiently large absolute constant. If $H<s_*$ enlarge constants, using $d_{i|j}\ge 1$ on the event in (S2). For each site list its successive records $T_x(r_i)$ of pair §1, followed by one extra record at index $N+1$, just before testing the site itself. All these states are observable before their coin, and the final record is strict since at that time the wall distance is one. At any pre-coin record the tip is connected to its site inside the ball of the record radius plus two, using the proposed triangle. For the final one use radius one.

Work on histories realizing a prescribed order of the records. Its maximal consecutive strings at single sites will be called runs. When testing for an order one can always stop with failure if the required order is lost or any site becomes unavailable before all its required records. Given the history through the preceding run end, the ordinary cost of any next run of length $j$ is at most $C 2^{-j/2}$. The first run uses the initial state. For runs ending before the final test this is pair §1. Appending a test costs at worst a constant in this estimate, by bounding its probability by one.

The estimates (P4) and (P5) also admit the following variants.

* If the next destination is the actual query, regard its radius as one. In place of (P2) and (P3), use directly
$$
    \Pr(I_x=1\mid\text{current state})\le
               C d_x^{-1/2}\min(h(x),1-h(x))                       \tag{S3}
$$
  by [(H16)](survival.md) for large distances and [(H3)](setting.md) at bounded ones. In the latter case testing forces the diagonal Green function to decrease by at least one. Thus in the geometric situation of (P5) the bound for a test is $C d_w^{-1/2}(d_w/D)^c(\rho/D)^c$, where $D=|w-z|$. The two walk costs follow as there. In (P4), when the distance at $z$ is only known to be at most $2s_*$, the cost of the test is at most $C(s_*/\rho)^c$, by the same outward estimate and (S3).
* In (P5) it is enough that the tip and target are both outside $B(w,200A s)$ and are joined by a path avoiding the component of $w$ outside $\overline B(z,2\rho)$. The tip need not be close to $z$. Its location was used only to ensure the local excursion estimate applies at $w$. The nearby wall at $z$ is still required. These same remarks apply to the test version.

## 2. Paying for an interrupted site

Fix a run at a site $z$ ending at an ordinary level $i\le N$. Suppose the runs up to and including the next run at $z$ have lengths $j_1,\ldots,j_k,j_{k+1}$, with $k\ge1$ intervening runs at other sites. We bound the conditional probability of these **next** runs, given the history at the indicated end at $z$, by
$$
                 C^{k+1} 2^{-\sum_{v=1}^{k+1}j_v/2}\,2^{-c i}.    \tag{S4}
$$
As in (P6), it suffices to handle large $i$. Use $r=r_i$ and a generic $\rho$ between $\sqrt{rH}$ and $2\sqrt{rH}$. Write $C_z$ for the current component of $z$ in the polygon inside the circle of radius $\rho$ about it. At each intervening run, at site $w$, track whether $w$ connects to the target $b$ avoiding $C_z$ from the preceding run end through the end of this run. The intervening sites need not all be distinct.

At the first failure of such a connection, stop. The following three cases justify the improved estimate on this run.

* If it fails immediately at the initial end at $z$, the tip connects to $z$ inside $C_z$. As in pair §4, the tip therefore connects to $b$ avoiding the exterior component of $w$ outside radius $2\rho$ about $z$.
* If it fails already at the start of a subsequent intervening run, the preceding intervening site still had a connection to $b$ avoiding $C_z$ at its run end. At this pre-coin state the tip connects locally to that site away from $C_z$. The resulting tip-to-target connection cannot meet the exterior component of $w$, since any such meeting would also connect $w$ to $b$ avoiding $C_z$. The tip is far from $w$ by separation of distinct sites in successive runs.
* If it fails during an intervening run, the triangle argument of pair §4 puts the new tip inside $B(z,2\rho)$ with a connection to $b$ avoiding the exterior component of $w$. The argument uses only the shrinking of $C_z$, retention of $w,b$ and the short new side connecting the pieces of the old path. It works also when the preceding endpoint had a pending final test at another site.

Thus the first failure always occurs strictly before the indicated end at $w$. The hypotheses of (P5) with the variants in §1 hold, since the current distance at $z$ is at most $r+1$ and the target remains at its original physical location. For clarity write $s_0,s$ for the first and last radii in this run, using one for an actual test. Then $s/s_0\le C 2^{-j_v}$, with $v$ indexing this run. Split the failure distance $d_w$ into dyadic ranges $[u,2u)$ beginning at $s$ and ending by $2D$. Reaching the range costs at most $C\min(1,\sqrt{u/s_0})$ by pair §1. When $2u<s_*$ use $s_*$ in that bound, changing only a constant since $u\ge1$. From there (P5) or (S3) bounds the remaining cost by
$$
                       C\sqrt{s/u}\,(u/D)^c(\rho/D)^c.
$$
Summing gives at most $C 2^{-j_v/2}(\rho/D)^c$. Use the ordinary costs before and after the improved run. The stopping estimate is conditional on the run start. It does not require conditioning the process on a future successful order.

If no failure occurs, at the end of the last intervening run the tip connects to the target avoiding $C_z$, via that run's site. The wall distance at $z$ is now at most $r$, and strictly greater than $r/2$ if another ordinary level is due. Apply (P4) to that next level or its test variant if $i=N$. This saves $C(r/\rho)^c$, and the subsequent $j_{k+1}-1$ records use the ordinary cost. There are at most $k+1$ choices of where the gain was taken, which is absorbed in $C^{k+1}$. Both gains are at most $C2^{-c'i}$ since $D\ge H$. This proves (S4).

## 3. Summing all orders

Fix a word of $p$ runs. For any one site, apply (S4) at all its interrupted ends. The groups of runs being charged are disjoint, since each begins just **after** a run at that site and includes the next run there. Use ordinary costs elsewhere. Take the geometric mean of the $n$ resulting bounds, one for each choice of site. With $i_j$ the depth of interrupted end $j$ this yields
$$
         C^p\,2^{-n(N+2)/2}
                             \prod_{\text{interrupted ends }j}2^{-c i_j/n}.
$$
Each site has exactly one final run, ending in the test. For a fixed list of site labels the word is determined by the sets of interrupted depths at each site, since these are increasing. The $n^p$ bound on the number of label lists is absorbed into a factor per run. Summation over the sets is bounded up to constants by
$$
                   \prod_{i\ge0}(1+C_n 2^{-c i/n})^n<\infty .
$$
This gives (S1). On the event in (S2), before the test of $x_j$ there was a fresh query at distance at most $uD_*$ from $x_i$ if $uD_*\ll H$. Thus some ordinary record there of radius at most $C u D_*$ has been reached. Use the last ordinary radius when $uD_*<s_*$, with a constant enlargement since $uD_*\ge1$. The record is in a run interrupted before that site's actual test by at least the indicated record at $x_j$. Its end depth is at least $\log_2(1/u)-C$. Reserve half its exponent for the factor in (S2) and sum the remaining convergent product. For larger $u$ use (S1). This proves (S2).
