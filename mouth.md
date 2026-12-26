# Localizing the last approach to a site

Use the [triangular explorer](setting.md). All distances between lattice sites are in units of the mesh. The two local observables used here are the indicator $I_z$ of a query at $z$ and the half-count $L_z$ of incident edge crossings in [length §1](length.md). We estimate their contributions **after** a possible return from far away. This includes returns after the first query of $z$.

## 1. A terminal position

Let $p:\mathbb H\to D$ be the physical inverse chart at the beginning of a history, with starting and target marks at coordinates $0,\infty$. Put $c_0=10i$ and use a length $N$ with $|p'(c_0)|/N=1+o(1)$. Write $w=p^{-1}(x)$ for chart coordinates. Take $d>0$ sufficiently small and fixed, then $N$ large enough. Suppose
$$
          |p^{-1}(z)-c_0|\le d/50 .
$$
Use a history with the following tube condition.

* All used triangles lie in a fixed bounded part of the closed half-plane chart. The final tip is within $d/50$ of $c_0-id$. Above height 3, the strand is in $|\operatorname{Re}w|\le d/50$ and its backward movement in height is at most $d/50$ between any two times there. After reaching height 4 it stays above 3.
* Use the actual traced strand. The same conditions with margins on the triangles suffice. All triangles of this history meeting a fixed neighborhood of $c_0$ have chart diameter $o(1)$ by [driver §1](driver.md), since $|p'(i)|\asymp N$. In particular a tube of width $d/100$ and backward movement at most $d/100$ from height 2 through the terminal height, preceded by heights below 2, allows these conditions. Errors $o(1)$ in the compact portions are harmless.

For using two histories, take the same $N=|p_1'(c_0)|$, the same lattice $z$, and require these conditions on both sides. They allow exactly matched triangles through the high part of the tube in charts agreeing there up to $o(1)$ in the chart coordinates. No matching of the low parts of the old boundaries is needed.

At this terminal position $z$ is live. With $S,h,W$ as in [(H6)](stages.md), one has absolute bounds
$$
          S\asymp dN,\qquad \min(h,1-h)\ge c,\qquad
                   W\ge c(dN)^{-1/2}.                             \tag{Q1}
$$
In fact the chart disk of radius $d/2$ about $c_0$ misses the used triangles and connects vertically to the target, so remains available. The final tip is a wall point within $O(dN)$ of $z$. Use distortion and the quarter theorem. The same radius bounds hold for each site a bounded number of steps from $z$.

Here is a direct proof of both color bounds. Stop the old strand geometrically at its first height $10-3d/2$ and join from there by the upward ray to infinity. In the initial chart this is a simple crosscut. At heights within $d/5$ of $10-2d$ all the old wall vertices within horizontal distance $2d$ of the axis are on the side of this crosscut prescribed by their color. Indeed all their assignments predate the crossing, by the backward bound and the triangle mesh error. Each such vertex joins the corresponding side of the traced segment through its triangle, without crossing it. Equivalently use its incident crossed edge and the sector in its own dual cell. The side colors are consistent along the strand and the extension lies above this band.

A triangular walk from $z$ has probability bounded below of following either of the following two routes until wall contact, with a tolerance $d/20$ in the chart. First go horizontally to real part $\pm d$ at height 10, descend there to height $10-2d$, then go across to the opposite real part. Use a short initial connection to $c_0$ if needed. These are uniform walk estimates by the invariance principle and Brownian full support. Indeed on the indicated patch $p$ differs from its affine expansion at $c_0$ by $O(d^2 N)$ by distortion, and $dN\to\infty$. One may use a smaller fixed tolerance for the unrestricted walk in affine coordinates. Both routes stay away from the used triangles up to the transverse passage. The transverse passage must cross the old strand, because the two ends are on opposite sides of the crosscut and the continuation ray is higher. The walk therefore first hits the wall on its approaching side. A primal edge cannot cross the traced strand without a colored endpoint. Thus the two choices give lower bounds for the two colors, proving (Q1).

## 2. A stopping test in the common patch

Call the remaining polygon at this position $D_0$. Write $\rho=0.3N$ in physical coordinates. For the future let $T^*$ stop just before the first triangle not contained in $B(z,4\rho)$. This uses the proposed triangle before its color decision. The whole ball with a mesh margin lies in $p(\{|w-c_0|<2\})$ by Koebe growth on the disk of radius 10 at $c_0$, since $2/(1+2/10)^2>1.3$. Thus the stopping test uses the same physical set in the two experiments.

For the proof in each experiment separately let $U$ be the component of
$D_0\setminus\overline B(z,\rho)$ adjacent to the target. Then
$$
                  D_0\setminus\overline B(z,3\rho)\subset U.        \tag{Q2}
$$
To see this, on each color arc of the wall, read from the target toward the tip, one sees first a portion of the original arc and then the newly assigned sites in their order of assignment. A new query appends to one arc. A triangle with the third vertex already known shortens one arc, by the polygon update in [setting §1](setting.md).

Every wall site beyond $2\rho$ therefore has a route to the target on its wall arc outside the closed $\rho$-ball. The original boundary is outside by the quarter theorem. Once an assignment is within $\rho+2$ of $z$ it has chart distance below $0.35$ from $c_0$, because $0.35/(1+0.35/10)^2>0.32$. All later assignments stay within chart distance $0.4$ by the tube condition, hence within $2\rho$ physically by the upper growth bound $0.4/(1-0.4/10)^2<0.44$. These estimates include the mesh margin on the wall edges. Now any component reaching beyond $3\rho$ has on its boundary a point beyond $3\rho$ of the polygon wall, by maximizing distance on its closure. Carry the wall route slightly inside the Jordan polygon to connect that component to $U$. This proves (Q2).

Stop at $T$ immediately before the first future triangle whose interior meets $U$. By (Q2), $T\le T^*$. The target neighborhood ensures such a triangle by termination. Until this first meeting $U$ stays present in the retained polygon, since it is open, connected and adjacent to the target. Thus at $T$ the tip joins the target away from $\overline B(z,\rho/2)$, through the upcoming triangle and $U$, using the interior of the polygon except at the marks.

Consequently each component of the current polygon inside $B(z,\rho/2)$ has just one color on the wall portions there. Indeed a path in that component between two opposite wall colors would have to meet the tip-to-target connection by the alternating order on the Jordan boundary. In particular at any site $v$ within a fixed number of steps of $z$ still live at $T$, with current radius $u_v$, the smaller harmonic mass satisfies
$$
                  \min(h_v,1-h_v)\le C(u_v/N)^c.                 \tag{Q3}
$$
To reach the other color the walk must go out to distance comparable to $N$. Apply the outward bound of [setting §3](setting.md) at a nearest wall point, allowing the trivial estimate for comparable distances.

## 3. Including returns after a query

For each such $v$ the probability, given only the history at the position of §1, of a fresh query at $v$ at or after $T$ is bounded by
$$
                           C d^c (dN)^{-1/2}.                    \tag{Q4}
$$
For a live site at $T$ its conditional chance of a later query is at most $C u_v^{-1/2}\min(h_v,1-h_v)$ by [(H16)](survival.md). At bounded radii use (H3), since testing forces a Green decrement at least one, or use (H1) and the martingale variance. Group live radii at $T$ in dyadic ranges $[u,2u)$ up to $C dN$. The probability of each such range is at most $C\sqrt{u/(dN)}$ by (H14) from the starting position of §1. Indeed the range requires reaching the live level $2u$, increasing this level to the fixed threshold of (H14) at bounded radii. Use a trivial bound at the top. Multiplying and applying (Q3) gives
$$
             \sum_{u\le C dN}
                 C\sqrt{\frac{u}{dN}}\,u^{-1/2}(u/N)^c
                       \le C' (dN)^{-1/2}d^c
$$
over these dyadic scales, proving (Q4).

Any traversed triangle within bounded distance of $z$ at or after $T$ needs a vertex there that was live at $T$ and is tested from $T$ onwards. In fact the triangle belongs to the polygon at $T$, and any vertices on its then wall are of the same color, by §2 applied to the component containing the open triangle. Traversal needs two colors. This reasoning also applies to a deterministic step whose vertices have all become known by the time of traversal. A finite union bound in (Q4) now shows that even if $z$ has already been tested before $T$, the **unconditional** cost at the starting position of §1 of such a late local traversal is at most $C d^c (dN)^{-1/2}$.

For $X_z=I_z$ or $L_z$ let $X_z^*$ count just the queries or half-edge contributions through the prefix stopped at $T^*$, including outgoing crossings of completed triangles. Then
$$
                E|X_z-X_z^*|\le C d^c (dN)^{-1/2}.              \tag{Q5}
$$
The expectation is conditional on the given initial history in §1. This follows from $T\le T^*$, the bounded local counts and the preceding estimate. The same bound with a changed constant works for bounded marks readable from a fixed neighborhood whenever the prefix value agrees with the full value if there is no further local traversal. In particular (Q1) and (Q5) make the error an arbitrarily small fraction of the starting Green weight by taking $d$ small and then the scale large. Only $T^*$ has to be shared in a coupling.
