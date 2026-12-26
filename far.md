# A detour between a first approach and a later local visit

Use mesh one, the marked polygon of [setting](setting.md), and the convention of [pair §1](pair.md) for $T_z(r)$, immediately before the first fresh query within distance $r$ of $z$, with $z$ still live. Let $d_0$ be the initial distance from $z$ to the nearest wall vertex. Fix $A\ge1$. There are constants $C,c>0$ depending at most on $A$ such that for $d_0\ge 4R$, $R\ge C r$ and $r\ge C$,
$$
 \Pr\left\{
 \begin{array}{l}
  T_z(r)<\infty,\ \text{then an exploration triangle reaching distance }R
     \text{ from }z,\\
  \text{then a traversed triangle meeting }B(z,A)
 \end{array}\right\}
             \le C d_0^{-1/2}(r/R)^c .                           \tag{F1}
$$
In particular this bounds the cost of leaving before a successful query at $z$. It also allows further local visits after that query. The same proof applies with fixed-factor slack in the radii, for instance when testing the trace itself instead of whole triangles. In physical units on compact interior patches the bound is $C\sqrt{\delta}(r/R)^c$, where the ratio of radii is unchanged on rescaling.

## 1. An outward excursion from a small neighborhood

Here is the tool for the case where the advancing tip goes into a part of the domain separated from the target. Start with a polygon $D_0$ with tip in $B(z,\rho)$, target outside $B(z,2R)$, and a wall vertex in $B(z,\rho)$. Suppose $1\ll\rho\ll R$. Select any collection of components of
$$
                        D_0\setminus\overline B(z,3\rho)
$$
each having a single color on its old wall there. Stop immediately before the first closed exploration triangle having a point strictly beyond radius $R$. The probability of this triangle being in a selected component is at most
$$
                             C(\rho/R)^c.                         \tag{F2}
$$
Only the open triangle is used for component membership. Its diameter is one.

We detail the energy proof, reversing the radial direction in [return §§2–3](return.md). Consider the selected white components first. In these components use the initial harmonic measure $h$ of black. On the other exterior components put zero, for this calculation only. Beyond radius $4\rho$ the resulting function has zero boundary values and is harmonic at interior sites. Use the continuous affine interpolation $\widetilde h$ and write $E(s)$ for its Dirichlet integral beyond radius $s$. For $s\ge 8\rho$ choose a radial cutoff $\chi$ vanishing through radius $s$, equal to one beyond $2s$, with slope at most $1/s$. By the square identity in return §2 and the elementary triangle energy bounds,
$$
              E(4s)\le C s^{-2}
                   \int_{s/2<|x-z|<4s,\ x\in D_0}\!\!\!\widetilde h^2\,dA
                        \le C\big(E(s/2)-E(4s)\big).
$$
For the first inequality test against $\chi^2 h$, using (U3) in physical coordinates. For the second apply the zero-endpoint Poincaré inequality on each arc of the corresponding circles. A full circle in $D_0$ is impossible because the polygon is simply connected and a wall point lies inside the circle. The first inequality also bounds $E(32\rho)$ absolutely by $0\le h\le1$. Iteration and summation by parts against $\chi$ alone as in (U4) now give
$$
 \sum_{v\in J(s)}\sum_{u\sim v} h(u)\le C(\rho/s)^c,\qquad
 s\ge 100\rho ,
$$
where $J(s)$ is the old wall in the selected white components beyond distance $s$. Neighbors here and below use the edges of all closed triangles of $D_0$. Use the cutoff with transition from $s/2$ to $s$. At these vertices the neighbors' values in the sum are the actual black harmonic measures. Replace them by the updated values under exploration with monochromatic extension into discarded pockets. The sum, denoted by $I(s)$, is a nonnegative martingale on this fixed set of wall vertices.

At the stop in one of these components, close the explored strand to a crosscut through the imminent triangle and then in the region beyond radius $R$ to an old wall point. Such an extension exists since no previous triangle has gone beyond this radius. For example, from a point of the open triangle outside the circle go radially outward to the first wall contact, using small perturbations and removing any retracing. This extension stays beyond $R-2$ and ends in the same exterior component. Use the side incident to the black arc of the original wall. On that side take $p$ equal to one minus the current black harmonic measure. On the other side put $p=0$. On any annulus well inside $(3\rho,R-2)$ the tip closure is absent and every newly queried vertex on the chosen side is black, since its color side is determined by the strand in its triangle. Both endpoints of each edge across the strand have modified value $p=0$.

For this step restrict to the **one** selected component of arrival, putting $p=0$ in all other exterior components. No new interior discontinuity within this annulus is introduced. Take a cutoff supported between $R/M$ and $R/2$, equal to one between $2R/M$ and $R/4$, with fixed-ratio transitions. Here $M$ is an arbitrarily large fixed constant and we take $R/\rho$ sufficiently large. As in (U5),
$$
               \sum_{uv}(\chi_u p_u-\chi_v p_v)^2
                                      \le I(R/M)+C .
$$
Only old white sites on the chosen side in this component can supply current. At unqueried interior sites with $p\ne0$ harmonicity is unchanged since no incident edge can cross the strand. The cutoff cost is absolute by the area of its two transition regions.

For almost every radius between $3R/M$ and $R/5$ the traced strand has an odd number of crossings in the selected component of arrival. Indeed it starts inside the circle and ends outside in this component, while all departures into other exterior components have matching returns. Each crossing has one incident subarc on the chosen side. By parity at least one such subarc leads to the old wall there. The interpolation of $\chi p$ is one at that wall and zero at the crossing. Integrating the Cauchy–Schwarz lower bound $1/(2\pi t)$ at radius $t$ gives an energy lower bound $c\log(M/15)$. Choose $M$ so large that $I(R/M)\ge1$ is necessary. Optional stopping gives (F2), interchanging colors for the selected black components. The same estimate after changing the constant covers bounded $R/\rho$.

## 2. A fixed component for each depth

Let $\sigma$ be the stop immediately before the first triangle going strictly beyond radius $R$ after $T_z(r)$. Using $R/2$ here instead covers any convention at equality in (F1). Set $s_j=2^{-j}r$ down to the last $s_J\ge s_*$ for a fixed sufficiently large $s_*>100(A+2)$. Partition success by the largest $j$ for which $T_z(s_j)$ occurs before $\sigma$. Write $s=s_j$, fix the history at this record, and denote its polygon by $D_0$. The record costs at most $C\sqrt{s/d_0}$ by [pair §1](pair.md). At this time all wall vertices have distance greater than $s$ and one is within $s+1$ of $z$. The tip is within $s+2$.

Put $\rho=\sqrt{sR}$. We can assume $R/r$ as large as needed. Let $C_-$ and $C_+$ be the components of $z$ in $D_0$ intersected with $B(z,\rho)$ and $B(z,2\rho)$, respectively. These sets are **fixed** at the record. The history at the record has $B(z,A+3)\subset C_-$, and the tip accesses $C_+$ near the proposed query. Call an exterior component of $D_0\setminus\overline B(z,3\rho)$ bad if it cannot be joined to the target in $D_0$ avoiding $\overline{C_+}$. Paths to boundary marks use interior points except at the ends.

Every bad component has a single wall color. To see it, join the tip to the target through $C_+$ initially. Keep only the tail after the last contact with $\overline{C_+}$ and connect to that contact through the small region. The tail misses every bad component by definition. More explicitly take an interior polygonal path with finitely many circle crossings, using the last departure from the closure. Its departure point inside $D_0$ is accessible from $C_+$, since locally the only separating boundary is the circle. The replacement path can stay within $B(z,3\rho)$ up to that departure. Thus a tip-to-target connection avoiding the bad components exists. A connection in a bad component joining opposite wall colors would have to cross it by the alternating boundary order in a Jordan polygon.

Consider the following stopping test through $\sigma$, starting at the record. At each pre-triangle state ask whether the current tip can be joined to the target avoiding $C_-$. If so, stop at the first such state. If the test never succeeds, the triangle at $\sigma$ must belong to a bad component. Otherwise choose a path in $D_0$ from an interior point of that triangle to the target avoiding $\overline{C_+}$. Consider the first triangle removed since the record that meets this path, including the imminent triangle at $\sigma$ as a candidate. The path is available up to that contact since it still leads to the target and earlier triangles missed it. The contacting triangle cannot meet $C_-$ in its interior. Otherwise the triangle, of diameter one and inside $B(z,2\rho)$, would connect the contact to $\overline{C_+}$. The current tip can therefore use it and the final part of the path to reach the target avoiding $C_-$. This contradicts failure of the test. The contact can be chosen in the open triangle by taking the path in general position at the finitely many edges and vertices.

## 3. Paying for the late visit

Suppose first $j<J$. On the specified success, through $\sigma$ no site within radius $s/2$ has been freshly queried, and $z$ remains live. Indeed such a query while live would give the next record. If the site were discarded earlier, the whole inner ball up to a mesh margin would be discarded with it, since no new wall could enter that ball before the next record. This precludes the required later visit. Thus the sites in $B(z,A+2)$ are interior and unqueried at every such stopping test, with current radii bounded above and below by constant multiples of $s$. Use the absence of closer wall vertices for the lower bound and monotonicity of conformal radius for the upper bound.

If the tip-to-target test succeeds, each component of the current polygon inside $B(z,\rho)$ meeting $B(z,A+2)$ has one color on its wall portions there. It lies in $C_-$, so opposite wall colors would contradict the connection. For any live site $v$ within $A+2$ of $z$ the smaller harmonic mass is therefore at most $C(s/\rho)^c$, by the outward estimate of [setting §3](setting.md) at a nearest wall point. A subsequent local traversal requires a fresh local query since the sites are all unqueried. By (H16) and a bounded union the conditional probability of this is at most
$$
                             C_A s^{-1/2}(s/\rho)^c.             \tag{F3}
$$
The test is a stopping time. We need only the stated necessary conditions on its observed history and do not condition the future on the chosen depth or on later success.

If $j=J$, some sites may already be tested. Again all wall contacts of each relevant component have just one color, and a later traversed triangle in $B(z,A+1)$ must have two colors on its vertices. Any vertices on the current wall of that triangle's component would have the same color. At least one of its vertices must therefore be freshly tested from this stop onwards, just as in [mouth §3](mouth.md). For any candidate still live, the same bound on the smaller harmonic mass holds by the upper radius estimate. Its conditional query probability is at most six times that smaller mass by the harmonic martingale and (H1). This gives (F3) again since $s<2s_*$.

Finally, if the connection test fails, (F2) bounds the conditional probability at the record of reaching $\sigma$ in a bad component by $C(\rho/R)^c$. At $\sigma$ the additional chance of the local test is at most $C_A s^{-1/2}$ by the same radius bound and (H16) when $j<J$, or trivially when $j=J$. Multiply and include the record cost. Together with (F3) this gives at most
$$
                 C_A d_0^{-1/2}\big[(s/\rho)^c+(\rho/R)^c\big]
$$
at this depth. Dyadic summation with $\rho=\sqrt{sR}$ proves (F1).
