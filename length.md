# Steps and first color queries

Use [the exploration and test convention](setting.md) of [Schramm and Sheffield, §3.1](https://arxiv.org/pdf/math/0310210#page=5). For one trajectory let $T$ count the traversed triangles, $Q$ the originally interior sites queried, and $B$ the original boundary vertices. Thus a deterministic turn is a step too. Use lattice spacing $\delta$ between adjacent sites.

## 1. An additive local test for steps

For each originally interior site $z$ put
$$
      I_z=\mathbf1_{\{z\text{ queried}\}},\qquad
      L_z=\tfrac12\#\{\text{crossed interior edges incident to }z\}.
$$
Each interior edge is counted at most once. We have
$$
 \tfrac12 I_z\le L_z\le 3I_z,\qquad
       T=1+\sum_{z\ {\rm interior}} L_z+
                    \tfrac12\sum_{z\ {\rm boundary}}
                    \#\{\text{crossed interior edges incident to }z\}.
                                                               \tag{L1}
$$
Indeed, the trajectory crosses $T-1$ internal edges. On first testing an interior site the outgoing edge is an internal edge touching it. Conversely the explorer must color the site to cross such an edge. The terminal half edges account for the $1$ in the step count. The boundary sum with its factor is at most $3B$.

While $z$ is live no edge touching it has yet been crossed or even belongs to a traversed triangle. On freezing by discarding its component, both $I_z$ and $L_z$ vanish. At any live stopping state their full values can be computed by the same rule in the remaining polygon. In particular a descent to a sufficiently large fixed conformal radius precedes the test, since just before a query $z$ is within one lattice step of the wall. Thus $L_z$ has the same continuation property as $I_z$ in any transfer of local expectations supported on the test. It is invariant under lattice translations and color exchange.

For a Lipschitz function $f$ on the plane, summing $f$ over centers of traversed triangles differs from $\sum_z f(z)L_z$ over the original interior sites by at most
$$
                 C\delta\,\mathrm{Lip}(f) T+(1+3B)\|f\|_\infty.
                                                               \tag{L2}
$$
Assign each triangle except the last to its outgoing edge and split equally between the two endpoints. The same proof for $f$ supported more than $2\delta$ from the original wall permits dropping the second term. These assertions compare the spatial measures for the completed trajectory. On a time prefix one must count only the edges crossed so far at each site.

## 2. Deterministic area counts and regular walls

For a window $A$ let $T(A)$ count traversed triangle centers there and let $Q(A),B(A)$ count queries and boundary sites there. Write $A^+$ for the closed $\delta$-neighborhood. Then
$$
             Q(A)\le T(A^+),\qquad
             T(A)\le 2\big(Q(A^+)+B(A^+)\big).                   \tag{L3}
$$
For the first bound use the triangle of the query. For the second, each traversed triangle has all three vertices among the counted sites. The planar straight-line graph on these sites with all available lattice edges has each such triangle as a distinct bounded face. A finite simple planar graph on $v$ vertices has at most $2v$ bounded faces, by Euler's formula applied to components. Both inequalities hold also for prefixes when queries are counted up to the end of the prefix. They hold for the full plane with the further savings of $2$ in the second bound when $v\ge3$, and each additional bounded triangular face with all vertices counted but not traversed gives a further saving of one.

Suppose the polygons lie in a fixed bounded set and the area of the $s$-neighborhood of their boundaries is at most $Cs$ for $\delta\le s\le1$. This holds, for example, if their boundaries lie within $C\delta$ of a fixed compact rectifiable Jordan curve, by a covering by $O(1/s)$ balls of radius $O(s)$. By packing lattice disks the number of sites within $s$ of a wall is at most $C' s/\delta^2$, so $B=O(\delta^{-1})$. At an interior site at distance $d$ from the original wall [the survival bound (H16)](survival.md) gives
$$
                E I_z\le C\min\{1,\sqrt{\delta/d}\}.
$$
Use the conformal radius in lattice units and a trivial bound for bounded radii. Sum over dyadic distances from $\delta$ up to $s$, treating the closest layer trivially. By (L3),
$$
       \delta^{3/2} E T(\{x:\operatorname{dist}(x,\partial D)\le s\})
                          \le C\sqrt{s+\delta}\qquad(0\le s\le1).
                                                               \tag{L4}
$$
The same bound holds for the queries. In particular $\delta^{3/2} E T$ stays bounded, and both errors in (L2) vanish in mean after multiplication by $\delta^{3/2}$. These bounds include the two marked ends. For compactly supported tests in a fixed interior region neither the boundary layer estimate nor a global perimeter bound is needed. Apply (L3) and (H16) in a slightly larger region for the first error in (L2).

## 3. Strict comparison of the two normalization constants

Suppose an interior transfer gives leading coefficients $c_I,c_L$ for $E I_z$ and $E L_z$ against the same positive profile. For this comparison it suffices to have the asymptotics
$$
   E I_z\sim c_I \sqrt{\delta}\,G(z),\qquad
   E L_z\sim c_L \sqrt{\delta}\,G(z)
$$
uniformly on compact interior sets of a regular approximating disk with separated marks, with $G$ continuous and positive there. Then
$$
                          c_I<c_L<2c_I .                          \tag{L5}
$$
The site density for the above lattice convention is $2/(\sqrt3\,\delta^2)$. In particular the limiting mean step measure in the bulk, before adjusting the lattice constant and using time $\delta^{3/2}$ per step, has density $(2/\sqrt3)c_L G$.

Here is a local proof of strictness. Work at lattice spacing one by rescaling. At each site $z$ in a fixed interior patch of the approximating disk, with probability at least $c\sqrt{\delta}$ we can force **both** a deterministic step and a missing triangle of (L3) within ten lattice spacings of $z$. In fact stop at a fixed large conformal radius $r$ in lattice units, taking $r$ large enough that on live stopping the ball of graph radius ten is entirely interior, by (H5) and the quarter theorem. By [the lower bound proof of (H16)](survival.md), the histories with both harmonic masses bounded below have probability at least $c\sqrt{\delta}$, using (H4) or the stated profile and the upper bound in (H16). There are then two disjoint paths except for $z$ from opposite wall colors to $z$ of uniformly bounded length, with other vertices interior. From the wall truncate each on its first contact with the ring of graph radius ten. The two landing sites differ.

We give a finite color prescription. Extend the two outer paths' colors up to and including their landing sites. Along the ring take a simple path from the black landing to a corner different from the white landing, avoiding the white landing. Color the ring path black. In translated and rotated triangular coordinates $(x,y)$ for $x+e^{i\pi/3}y$, use $z=(0,0)$ and this corner $(-10,0)$. Color black the straight radial row $(-j,0)$ for $0\le j<10$, and the two sites $(1,0),(0,1)$. Color every other site strictly inside the ring white.

The white sites in this open ball are connected and reach the white landing. Indeed the ring of radius nine with the single radial row point removed is connected. A landing other than $(-10,0)$ has an inward neighbor on that remaining ring. To see the interior connections, use the graph norm $\max(|x|,|y|,|x+y|)$. Every white site with $y>0$ can move in the positive $y$ direction to the ring of radius nine, and one with $y<0$ in the negative direction. On $y=0$ the white sites have $x\ge2$ and can move to the right. All the inner black sites have prescribed black access to their own wall arc.

These finitely many requirements hold at every future query with conditional probability bounded below by an absolute positive constant. Use independent site uniforms restricted in advance to the appropriate end intervals of length $1/6$ from (H1). Complete the coloring after exploration, respecting the prescriptions even at never queried sites. Such completion does not change the traced interface. Every edge between the two wall-connected colors belongs to this interface in the sense that the interface crosses the edge. Indeed the bichromatic edges define the strand between marks and disjoint closed dual loops. A loop crossing the edge in question would separate one of its endpoints from its path to the wall in its own color.

In particular $(0,0),(1,0),(0,1)$ are all queried, since each has an adjacent wall-connected white site. Their monochrome triangle is an extra bounded face which cannot be traversed. Also consider the two triangles on the edge from $(-4,0)$ to $(-3,0)$. Each has two black vertices and a white third vertex, all connected to the appropriate walls, so both triangles are traversed. At the second visit the incoming edge is bichromatic and the opposite vertex is one of the two black vertices, known from the earlier triangle. This gives the deterministic step. All these vertices are interior at the stopping time, so the two traversals occur after stopping.

Finally choose centers $z$ on a sublattice of spacing $30$ in lattice units in the fixed patch. There are at least $c\delta^{-2}$ disjoint opportunities. No independence is needed. In expectation these give at least $c'\delta^{-3/2}$ distinct deterministic steps and as many extra faces. Thus $E(T-Q)$ and $E(2Q+2B-T)$ are both at least $c'\delta^{-3/2}$. Apply (L1), the Riemann sums over compact interior regions and (L4) on the disk to obtain (L5). This comparison gives strict inequalities independently of the precise values of the one-point constants.
