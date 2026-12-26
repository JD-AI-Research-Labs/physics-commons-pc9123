# Adding the incident edge counts

The ordered asymptotic also holds for any choice of one mark $X_i\in\{I_{x_i},L_{x_i}\}$ at each site. Use the notation of [the multipoint theorem](multipoint.md) and [the incident half-count convention](length.md). Write $c_{X_i}$ for the corresponding constant in (G1). Then
$$
     \lim_{\delta\downarrow0}\delta^{-n/2}
        E\left[\mathbf1_{\{t_1<\cdots<t_n<\infty\}}\prod_{i=1}^n X_i\right]
       = \widehat G_D(z_1,\ldots,z_n)
                    \prod_{i=1}^n\frac{c_{X_i}}{\sqrt2\,a_4}.      \tag{Z5}
$$
The order still refers to **first queries**. The incident crossings counted by $L_{x_i}$ may occur later. Summing over orders gives the unordered mixed moments. Convergence is locally uniform off the diagonals.

## 1. Cutting off the first mark

Use $x=x_1$, $X=X_1$ and $R_\delta=\sqrt\delta$ in physical coordinates. After the test of $x$, take the stopping rule $\sigma$ just before the first triangle not contained in the physical disk $B(x,R_\delta)$. The target is outside the disk. Through this prefix let $X^*$ be the value of the first mark counting only completed triangles and their outgoing crossings. On a miss use zero for both marks. The prefix value is observable at the stop and satisfies $0\le X^*\le X\le 3I_x$. We have
$$
             E(X-X^*)=o(\sqrt\delta).                             \tag{Z6}
$$
Indeed any loss requires a traversed triangle within two spacings of $x$ after a triangle reaches physical radius $R_\delta$. The latter triangle is itself far from the local patch. Use [the detour estimate (F1)](far.md) starting from $T_x(s)$ with a sufficiently large fixed $s$ in lattice units. This record precedes the query, so the bound is $C\sqrt\delta\,(\delta/R_\delta)^c$ with constants allowed to depend on $s$.

We need the stronger estimate on simultaneous tests. Write $O=\{t_1<\cdots<t_n<\infty\}$. For $n>1$,
$$
             E[\mathbf1_O(X-X^*)]=o(\delta^{n/2}).               \tag{Z7}
$$
Work on $O$ with a loss, and let $V$ be the first pre-triangle state from $\sigma$ at which a traversed triangle meets the radius-two lattice neighborhood of $x$. This is a stopping rule, since the incoming triangle is known. Its occurrence with $x$ tested costs $o(\sqrt\delta)$ by the preceding detour estimate, even without requiring a loss or the other tests.

Use the records in [switches §1](switches.md), choosing $s_*$ sufficiently large for [the late traversal estimate (F4)](late.md) at local radius two. In lattice units $D_*\asymp\delta^{-1}$ by separation and interiority. Here is a bound for the joint event with $V$ finite, partitioned by observable records.

* If any other site's record occurs after $T_x(r_N)$ and before $V$, (F4) bounds this case by $O(\delta^{n/2+c})$.
* For small fixed $\eta>0$ take an ordinary level $r_j\in[\eta/(2\delta),\eta/\delta]$, possible for all sufficiently small $\delta$. If any other site already reached this level before $T_x(r_N)$, it has a wall vertex within $C\eta/\delta$ at the test of $x$. Indeed the corresponding fresh query has been made, and distance to the complement cannot increase. A nearest wall point gives a wall vertex within one extra spacing. By (S2) and the prescribed order, the cost of this case is $O(\delta^{n/2}\eta^{c_n})$.
* Otherwise, at $V$ all other tests are still pending, and each required site must be live. They have not reached level $r_j$. The local triangle at $V$ cannot give a record at a different site by separation. Thus the remaining sites have wall distances at least $r_j$, since only a fresh query could have put a wall vertex closer than this. By (S1) the remaining probability of testing them all is at most $C_n(\delta/\eta)^{(n-1)/2}$. Multiply this conditional bound by $o(\sqrt\delta)$ from the occurrence of $V$ with $x$ tested. No future order restriction is imposed in that multiplication.

Dividing by $\delta^{n/2}$ and then taking $\eta\downarrow0$ proves (Z7). Thus the first mark may be replaced by $X^*$ in (Z5) at negligible scaled cost, since all other marks are bounded.

## 2. Weighting the stopped polygon

Weight the histories through $\sigma$ proportionally to $X^*$. Their remaining polygons converge to the same rooted slit law $D^*$ as in [rooted.md](rooted.md). To verify this, first weight complete paths by $X/E X$. At the ordinary fixed-radius record of rooted §1 the change of density is now $E[X\mid\mathcal F_T]/E X$, with value zero on a miss of the record. The test is still live there and no incident crossing has yet occurred, by [length §1](length.md). Formula (G1) cancels the mark constant and gives exactly the same continuum tilt as before. The bound by three times the query indicator gives the same detour estimate up to constants, so rooted §2 applies through $\sigma$. Finally (Z6) and (G1) give $o(1)$ total variation error on replacing the tilt by $X^*/E X^*$. This latter density uses only the stopped history, preserving the ordinary conditional continuation.

## 3. Induction

The case $n=1$ is (G1). Under the stopped tilt let $Y_\delta$ be the ordered expectation of the product of the remaining marks in the polygon at $\sigma$, times $\delta^{-(n-1)/2}$, or zero if any required site is no longer live. No other specified site can be tested between the query of $x$ and $\sigma$, by the shrinking disk and fixed separation. On live sites the continuation rule for both marks is exact. Consequently the left-hand expression in (Z5) before taking its limit is
$$
       \delta^{-1/2} E X^*\ \cdot E^{X^*}Y_\delta+o(1),
$$
by (Z7) and the ordinary continuation at $\sigma$.

Apply the induction hypothesis to the converging random polygons as in [multipoint §2](multipoint.md). For uniform integrability, restrict first to remaining sites with physical wall-vertex distances above $\eta$ at $\sigma$. There (S1) and bounded marks give $Y_\delta\le C_n\eta^{-(n-1)/2}$. On live histories with a smaller distance there was a wall vertex equally close to that site just before testing $x$, since the only added wall vertices are in the shrinking disk. Discarding parts of a polygon adds no new vertices. Thus (S2) bounds the restricted tilted expectation by $C_n'\eta^{c_n}$, as in multipoint §2, using $X^*\le 3I_x$, the corresponding bounds on all other marks and $E X^*\asymp\sqrt{\delta}$. This proves uniform integrability. Now (Z6), (G1) and the same recursion (Z3) prove (Z5).
