# Arbitrary Jordan domains need a qualification about time at an endpoint

A bounded Jordan domain and an ordinary inner triangular-grid approximation can force **every** interface with the prescribed endpoints to have diverging duration in units of $\delta^{3/2}$ per step. In the example the rescaled paths even stay uniformly near their starting point throughout every fixed bounded time interval. No probabilistic input is needed. The full Euclidean $3/2$-dimensional Minkowski content, defined using areas of neighborhoods, is also infinite for every continuous crossing starting there, already on each nontrivial initial arc. The example concerns the formulation of part (ii) in [PC-9123](https://openrsi.foundation/openrsi-physics/commons/p/PC-009123/). It places no restriction on the one-point question in the bulk.

## 1. Domain and lattice approximation

Use coordinates $(x,y)$ for $x+e^{i\pi/3}y$. Euclidean distance is comparable with coordinate distance by absolute constants. For $n\ge1$ put
$$
      r_n=2^{-n},\qquad w_n=r_n^6,\qquad m_n=r_n/w_n=2^{5n}.
$$
Join blocks $[r_n,2r_n]\times[0,r_n]$ along their common vertical intervals, tapering down to the point $a=0$. In each block narrow the vertical section on the strips
$$
       [r_n+jw_n,r_n+(j+1)w_n],
                   \qquad j=1,3,5,\ldots,m_n-3 .
$$
Keep only heights $[0,r_n/4]$ for $j=1\bmod 4$ and $[3r_n/4,r_n]$ for $j=3\bmod 4$. More precisely form a closed polygonal block as the union of closed rectangles, one on each column of width $w_n$, using the indicated heights on odd columns in the list and the full height on the others. Take the interior of the union of all blocks with $a$ included. Mark $b=(1,1/4)$ on the far right wall.

This is a simply connected Jordan domain $D$. The upper and lower boundaries in each block are the two disjoint step paths, completed by vertical segments at jumps of height. Adjacent jumps affect at most one side at a given location, and the two boundary paths stay disjoint through each seam. They are simple arcs continuous up to their common endpoint $a$, since all blocks with index at least $n$ lie within distance $C r_n$ of $a$. The right wall closes the Jordan curve.

Use $\delta_n=w_n/64=w_{n+1}$. On this mesh take the triangular cells whose interiors lie in $D$, take the interior of their closed union and keep the component containing a fixed bulk point in the first block. The lattice polygon obtained is **exactly** the interior of the union of the first $n+1$ closed blocks. Indeed all their cuts and seams are grid aligned. In the next column immediately to the left of $x=r_{n+1}$ no triangle can fit. Each possible elementary triangle there projects onto the whole column of width $\delta_n$ in $x$ and spans at most $\delta_n$ in $y$. This column meets alternating cuts in block $n+2$ with spacing $2w_{n+2}=\delta_n/32$. The required vertical oscillation exceeds $\delta_n$. The column is therefore empty of admissible triangles.

Choose $a_n$ at the midpoint of the lowest edge on the left end wall, and $b_n$ a nearest edge midpoint on the right wall to $b$. These are valid marks in the [Schramm–Sheffield formulation, §3.1](https://arxiv.org/pdf/math/0310210#page=5). The domains increase to $D$, and the marked Jordan boundaries converge uniformly up to reparametrization. The shared boundary portions agree and the replaced tail and closing segment have diameter $O(r_{n+1})$. This is an inner approximation with marked boundary convergence. We do not require Hausdorff error of order one mesh in arbitrarily thin passages.

## 2. Forced duration

Consider any continuous crossing from $a_n$ to $b_n$. Before first reaching $x=2r_n$ it must meet the strip midlines of block $n$ in order. Take the first hits. Their heights alternate between the two intervals in §1. The total variation in the $y$ coordinate through these hits is at least $c m_n r_n$. A lattice interface step in [the triangle convention](setting.md) has length at most $C\delta_n$, so even the duration before leaving this block is at least
$$
                   c\,\delta_n^{1/2} m_n r_n
                     = c\,\frac{r_n^2}{8\sqrt{w_n}}\ \longrightarrow\ \infty
$$
in the proposed units. Multiplication by any fixed positive lattice constant preserves divergence. Until this exit all points have distance at most $C r_n$ from $a$. Thus on every fixed bounded time interval the paths converge uniformly to the constant $a$. They cannot converge in that topology to a nonconstant, continuously parametrized path starting at $a$ and making progress in finite time. In particular there is no convergence as curves with finite total duration.

## 3. Neighborhood areas in the same example

Let $K$ be the trace of any continuous initial segment from $a$ in $\overline D$ reaching a positive $x$ coordinate. For every sufficiently large $n$ the trace crosses all intervening gaps between successive cuts in block $n$. More explicitly, use the portion from the **last** hit of one midline before the first hit of the next to that next hit. This portion stays between these midlines. At each height between $r_n/3$ and $2r_n/3$ it therefore meets the column of full height between their two cuts.

Take $\epsilon_n=w_n/100$. Select points at heights separated by $10\epsilon_n$ in that middle interval in each gap. Their Euclidean $\epsilon_n$-balls are pairwise disjoint, since different gaps are separated by a cut of width $w_n$ and the lattice coordinate map has smallest singular value $1/\sqrt2$. Each ball has area at least $c\epsilon_n^2$ inside $D$, even for centers on a wall, by the width of the full-height column. Consequently
$$
       \operatorname{area}\{z\in D:\operatorname{dist}(z,K)<\epsilon_n\}
                              \ \ge\ c m_n r_n\epsilon_n\ \ge\ c' r_n^2 .
$$
Multiplying by $\epsilon_n^{-1/2}$ gives divergence. Since $\epsilon_{n+1}=\epsilon_n/64$, monotonicity of the area gives the same divergence over **all** radii tending to zero.

This is a geometric obstruction to an unqualified statement about the whole trace with an ordinary clock starting at the marked end. It applies also to a continuous SLE trace in this domain. The full-neighborhood calculation alone does not identify a sum of local content measures on compact subsets of $D$. Nor does the example address convergence timed from an interior cutoff, or a convention that leaves the path at the endpoint for all finite times when the initial duration is infinite.

## 4. A boundary dimension threshold for wall errors

For the positive boundary layer estimates [(L4)](length.md) and [(M11)](moments.md) the linear area assumption can be weakened. Write $a_\delta(t)$ for the area within distance $t$ of the boundary of the approximating polygon. For every fixed $p\ge1$ and $\delta\le s\le1$,
$$
  \delta^{3/2}\left\|T(\{x:\operatorname{dist}(x,\partial D)\le s\})\right\|_p
      \le C_p\!\!\!\sum_{\substack{t\ {\rm dyadic}\\ \delta\le t\le 4s}}\!
                      \frac{a_\delta(8t)}{\sqrt t}.               \tag{L6}
$$
In fact the number of grid squares of side $t$ meeting a layer at distance of order $t$ is at most $a_\delta(8t)/t^2$, by disjoint areas. Each costs $C_p t^{3/2}$ after normalization, by (M7). For the innermost layer take the smallest dyadic $t\ge\delta$ and count sites there, including original wall sites, by packing. Use (L3) for the extra layer. The same proof applies to queries.

Thus uniform vanishing of the right-hand sum as $s\downarrow0$ suffices for removal of a boundary layer at every moment order. In particular, if $a_\delta(t)\le C t^{2-d}$ for $\delta\le t\le1$, $1\le d<3/2$, the bound is $O_p(s^{3/2-d})$ in the stated $L^p$ norm. This condition addresses the wall errors. To deduce full convergence from interior results one must still meet the hypotheses of those results and the hypotheses on unparametrized curves.

At the critical exponent $d=3/2$ a uniform bound of this form need no longer suffice, even for marked Jordan convergence. Repeat §§1–2 with
$$
          w_n=r_n^4,\qquad m_n=2^{3n},\qquad \delta_n=w_n/16=w_{n+1}.
$$
The first column beyond the retained blocks still meets both kinds of cuts since it spans $16$ strips of width $w_{n+2}$. The same inner approximation proof holds. The forced duration is now bounded below by an absolute **positive constant** $c$ independent of $n$, since $r_n^2/\sqrt{w_n}=1$. Until that time all trajectories stay within $C r_n$ of the start. Any continuous limit on a time interval containing $[0,c]$ is therefore constant on this initial interval. This is inconsistent with a natural parametrization advancing from the start without an initial holding interval. In particular the wall contribution cannot vanish uniformly as in (L6) with a vanishing right side, since points of the initial segment are within $C r_n$ of a marked boundary point.

To check the area bound, an entire block has boundary length at most $C r_n^2/w_n=C r_n^{-2}$. For blocks with $w_n\ge t$, the $t$-neighborhoods thus have total area at most $C\sum_{r_n^4\ge t}t r_n^{-2}\le C'\sqrt t$. Enclose all smaller blocks together in a ball of radius $C t^{1/4}$, which also costs $O(\sqrt t)$. This applies to every approximating polygon, including the terminal cut, and to the limiting Jordan boundary. In the limit this exponent is attained in order. At $t=w_n$ the neighborhood contains a fixed fraction of the $n$th block by the spacing of its vertical walls, of area comparable with $\sqrt t$. Thus the upper Minkowski dimension of the limiting boundary is exactly $3/2$. This gives the sharp threshold for a guarantee of vanishing discrete wall contributions from such a power bound alone.

## 5. Diverging initial duration even at the critical area exponent

In the version of §4 the lower bound on initial duration can be strengthened from a fixed delay to divergence **in probability**. We use only [(H14) and (H16)](survival.md) and [(M1)](squares.md). Fix a large constant $K$. Write $\delta=\delta_n$ and in block $j$ put $r=r_j$, $w=w_j$ and $l=w/\delta$.

### Disjoint tests in a passage

Between two neighboring cuts, the full-width column contains a passage of width $w$ in the middle range of heights $[r/4,3r/4]$. Its two vertical sides are opposite boundary colors. Indeed one cut comes from each of the two opposite boundary arcs. Each horizontal interval across the passage at a height strictly inside this range is a crosscut separating the starting end from the target. Order these gates in the direction of progress, which alternates from passage to passage. We use coordinate heights, and their Euclidean scale differs by at most absolute constants.

Choose test centers down the centerline, separated by $10K w$ and at least $10K w$ from the ends of the passage. For each center take gates at longitudinal distances $2K w$ before and after the center. Stop immediately before the first closed exploration triangle touching each successive gate. These are ordered stopping times, since before such a contact the path of traversed triangles has not crossed the gate. The open part beyond the gate remains completely available, connected to the target. The current tip can reach it through the imminent triangle and the gate. For precision, shift the gate height by less than one lattice spacing to avoid vertices. The contact is accessible in the open interval of the gate by perturbing within the triangle, since only a transverse intersection with a side of the triangle or with the wall can occur away from vertices. The same description holds for a stop at a later gate even if the earlier portion meandered around the entrance. These gates are nested crosscuts of the original polygon.

Take sites $A$ in a ball of radius $w/20$ about a given center. Assume $l$ larger than a fixed constant. At the first gate, all sites in $A$ are live with wall distance comparable to $l$ in lattice units. Their harmonic measures of both colors are uniformly positive. A walk can reach either vertical side inside the untouched passage by following a transverse tube of width a small fixed fraction of $w$ with positive probability, by the invariance principle. Thus conditionally on this first history, the number $X$ of tests in $A$ over the whole future has
$$
                          E X\ge c l^{3/2},\qquad E X^2\le C l^3 .
$$
Use (H16), (M1) in the current polygon and $|A|\asymp l^2$. Constants are independent of $K$.

At the second gate, fix $z\in A$ still live and write $d$ for its present wall distance in lattice units. We have $c\le d\le C l$. In the component containing $z$ within distance $c_0 K l$ all current wall contacts have one color for a small absolute $c_0$. Indeed a path from the current tip to the target through and beyond the second gate misses this component. It goes through the imminent triangle and thereafter in the untouched forward part. The ball can meet other passages but the walls separate them, since the center is far from both passage ends. Any path linking opposite colors in this component would intersect that tip-to-target path. The outward walk estimate of [setting §3](setting.md) at a nearest wall point therefore bounds the minority mass at $z$ by $C(d/(K l))^a$ for some $a>0$. By (H16) the conditional chance of a later test is at most
$$
                         C d^{-1/2}(d/(K l))^a .
$$
For bounded $d$ the same assertion follows from the harmonic martingale, since on testing the final color is chosen with probabilities at least $1/6$ each.

Conditional on the first gate, the probability of being live at the second gate with $d\le u$ is at most $C\sqrt{u/l}$ for $u\ge1$. Use (H14) at a sufficiently large fixed multiple of $u$ since a live conformal radius at most $4u$ has then been reached. For $u$ comparable to $l$ use the trivial bound. Summing the preceding display over dyadic distances thus gives an upper bound $C K^{-a}/\sqrt l$ per site for tests after the second gate. In particular with $K$ fixed sufficiently large, the number of tests in $A$ **between** the gates has mean at least $c l^{3/2}/2$ and second moment at most $C l^3$, conditionally on the first gate. By the second moment inequality there is a uniform positive conditional probability of spending at least $c' w^{3/2}$ in normalized steps between these gates.

### Accumulation over many passages

For $r$ small there are at least $c_K(r/w)^2$ windows in this block, since there are order $r/w$ passages and each has order $r/(K w)$ longitudinal opportunities. Denote the number by $m$. The gates are encountered chronologically, so the chance that fewer than a fixed positive fraction of the $m$ tests succeed is at most $C\exp(-c m)$ by bounded martingale differences applied to the success indicators minus their conditional expectations. Their disjoint times then give at least
$$
                          c_K(r/w)^2 w^{3/2}=c_K
$$
of normalized duration within the block traversal, using $w=r^4$.

Use all blocks $\lceil n/3\rceil\le j\le\lfloor2n/3\rfloor$. Throughout this range $l$ tends uniformly to infinity and $r$ to zero. The exceptional probabilities just obtained have sum tending to zero. All these blocks must be crossed before first exit from the tail $x\le 2 r_{\lceil n/3\rceil}$. Thus the duration to exit that tail tends to infinity in probability. On every fixed bounded time interval the paths converge in probability uniformly to the starting point. This strengthens the deterministic delay statement in §4 for the harmonic explorer itself.
