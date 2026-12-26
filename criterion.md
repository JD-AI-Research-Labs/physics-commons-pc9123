# Exactly when first moments also converge

The sufficient area bound in [whole §1](whole.md) can be expensive in domains where the interface avoids most of a long boundary. Here is a different criterion using **only the initial polygon**, with a converse. Keep the assumptions there on marked Jordan convergence but drop (N6). Use the natural clock defined by conformal transport on the open curve, assigning zero endpoint atoms. The identification with ordinary tube area for arcs meeting the endpoints under (N6) remains a separate conclusion of whole §3.

For each mesh count the interior lattice edges between two original boundary vertices of opposite colors. Let their number be $J_\delta$, excluding the two marked boundary edges. For an original interior vertex $z$ let $d_z$ be its distance to the original boundary in physical units, $S_z$ its conformal radius in mesh units and $h_z$ its original discrete harmonic measure of black. Put
$$
     B_\delta(s)=\delta^{3/2}\left[
              J_\delta+\sum_{d_z\le s} S_z^{-1/2}\sin(\pi h_z)\right].       \tag{N10}
$$

The following three conditions are equivalent.

1. $\lim_{s\downarrow0}\limsup_{\delta\downarrow0} B_\delta(s)=0$.
2. With the step normalization of whole §1 the paths and durations converge jointly as there, and mean durations converge to a finite expectation.
3. The expected duration of the natural clock is finite and the mean normalized discrete durations converge to it.

In particular convergence of just the first moments to the correct finite answer suffices for convergence in law with that clock. There is no assertion that convergence in distribution by itself forces uniform integrability.

## 1. Tests of cells next to the wall

Estimate [(H16)](survival.md) in fact holds at **every** initial radius for the query probability. We only need to treat sites within a fixed large graph distance $m_*$ of the boundary, by Koebe's theorem and equivalence of lattice and Euclidean distances. There $S_z$ is between two absolute positive constants. The query event has probability at most $6\min(h_z,1-h_z)$ by [(H1)](setting.md), since the terminal color has each probability at least $1/6$ given a first query, just before its toss.

For the converse let $m\le m_*$ be distance in the full lattice graph to a nearest boundary vertex $v$. The entire graph ball of radius $m-1$ is interior. Until a fresh query in this ball it stays connected and entirely untested. If discarded, its sites all freeze to the color of $v$, because an untested path in the ball reaches a neighbor of $v$ and has access to that wall color. To check this also at the instant of a discard, extend frozen colors into all discarded components. Adjacent unqueried vertices cannot be separated by a cut along lattice edges with known endpoints. An edge from an unqueried vertex to an original wall point remains on the unqueried side at that point. A discarded component is monochromatic on its whole boundary. Thus the probability of a fresh query somewhere in the ball is at least the chance that the terminal color at $z$ differs from that of $v$, at least $\min(h_z,1-h_z)$.

Stop **before** the first such query, on success. Its proposed site $y$ has neighbors of both colors on the current wall. From $z$ one can reach $y$ inside the ball through still interior vertices. Consequently both wall colors are accessible by paths of bounded length. The local Menger and forcing argument at the end of [survival](survival.md) gives a conditional probability bounded below of querying $z$. In detail, in the ball enlarged by two graph steps no one vertex other than $z$ can block all access to the wall, by detouring at neighbors around a removed interior vertex and stopping on any earlier wall hit. Both colors being accessible, connect their two terminal sets to separate vertices and then a common sink as there. This yields disjoint paths apart from $z$ to opposite colors within a bounded set. Force the respective colors whenever their interior vertices other than $z$ are queried. This has a fixed positive probability and precludes a monochrome discard of $z$. The case $y=z$ is immediate. This proves the claimed all-scale comparison, including zero weights.

## 2. Cost of a boundary layer

Every one of the $J_\delta$ edges must be crossed. Its endpoints separate the two marks in cyclic order, so the interior chord separates them in the polygon. Conversely any crossed edge with both endpoints on the original boundary is one of these chords. All other internal crossings touch a tested interior site. There are at most six such crossings per tested site, and each first query has a distinct outgoing edge. Therefore for the number $N_\delta(s)$ of internal crossings with midpoint at distance at most $s$ from the original polygon wall, and $s\ge2\delta$,
$$
        c B_\delta(s-\delta)
           \le\delta^{3/2} E N_\delta(s)
           \le C B_\delta(s+\delta).                                \tag{N11}
$$
This uses only §1, and includes steps requiring no query. Replacing the crossing count by the corresponding prefix measure of all steps at terminal time only shifts locations by at most $\delta$ and adds the last step.

Condition 1 now permits removal of compact cutoffs in first mean exactly as in whole §2 using (N11) and [the interior theorem](interior.md). For fixed $s$ the boundary layers of the polygon and limit are nested in those of the other at width $2s$ eventually, for points in the polygon. As in whole §2 count points outside the limit as belonging to its omitted layer. Interior convergence holds in first moment by [(M7)](moments.md). Taking monotone cutoffs gives finiteness and convergence of expectations, as well as uniform convergence in law of the prefix clocks jointly with the curve, hence 2. Clearly 2 implies 3. Finally under 3 subtract the convergent interior expected mass for a continuous cutoff vanishing within $2s$ of the limiting wall. For all small enough meshes the subtracted part omits every crossing counted by $N_\delta(s)$. Taking cutoffs increasing to one in the open domain and using the finite limiting mean proves 1 by the lower bound in (N11).
