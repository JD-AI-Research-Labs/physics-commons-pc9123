# Conditioning on one successful query

Use the mesh, marked kernel convergence and half-plane charts of [interior §1](interior.md). Fix interior lattice sites $z_\delta\to z\in D$. Under conditioning on the event $I_{z_\delta}=1$, stop immediately after testing this site. Then the following converge jointly.

* In the initial half-plane the ordered prefix, considered up to reparametrization in the compactified metric of Schramm and Sheffield, converges to two-sided radial $\mathrm{SLE}_4$ from $0$ toward $\infty$ through $F(z)$, stopped at $F(z)$.
* The remaining marked polygon converges in the marked kernel sense to the corresponding slit domain in physical coordinates, with tip at $z$ and the same target. This statement can be based at any fixed $o\in D\setminus\{z\}$, which remains interior with probability tending to one. In particular any fixed finite list of other distinct interior sites with distinct limiting positions away from $z$ remains live with probability tending to one.

The same assertions hold with stopping just before the test, or with stopping just before the first triangle leaving a physical disk $B(z_\delta,R_\delta)$ **after** the test, for $R_\delta\to0$, $\delta/R_\delta\to0$. Use an arbitrary cemetery value for a state in which the chosen base point has been lost.

## 1. Stopping at a fixed radius

Write $\mathbb P_z^*$ for the two-sided radial law stopped at $z$, transported between the two charts as necessary. The facts about this continuum law we need are the following.

1. Before $z$, it is the Green-function change of measure from ordinary chordal SLE. On first reaching a small fixed physical circle of radius $r$ about $z$, at time $\sigma_r$, the density on stopped histories is
$$
          \mathbf 1_{\{\sigma_r<\infty\}}\,
             \frac{G_{D_{\sigma_r}}(z)}{G_D(z)} .                \tag{R5a}
$$
   Here $D_s$ has the moving tip and fixed target. See [Lawler and Werness, §§2.3–2.4](https://arxiv.org/pdf/1011.3551#page=11). This is also the ratio of the continuum profiles in [interior §1](interior.md). For stopping at a fixed physical circle the density process is bounded up to contact by the distance bound on the conformal radius. One can first restrict the contact to bounded times and then exhaust.
2. The path extends continuously to $z$ by [Lawler's terminal continuity theorem](https://arxiv.org/pdf/1104.1620#page=1). Before then it is simple, otherwise away from the boundary and avoids every other fixed point almost surely by the local change of measure. Thus it is a simple slit through its terminal point. Its bounded half-plane image has finite terminal capacity, and the slit maps and tip converge there by the simple-curve Loewner equation. In particular the physical slit domains with tip and target converge in the marked sense as $r\downarrow0$.

For a small fixed $r>0$ with $\overline B(z,2r)\subset D$, take the lattice record $T=T_{z_\delta}(r/\delta)$ of [pair §1](pair.md), just before the incoming query. In the **ordinary** law its indicator of success, stopped path and marked state converge to their chordal counterparts at $\sigma_r$, with failure values on a miss, for almost every such $r$. We give the details to justify the random stopping time.

Use [interior §3](interior.md) and SS convergence in a joint almost surely converging representation. Restrict initially to bounded half-plane times. The kernel comparison proving (N4) holds also at any sequence of polygon endpoints whose capacities stay bounded and converge. In that proof the same compactness argument identifies the actual time with the polygon time along every subsequence. Conversely endpoints with bounded actual times are covered by taking a larger finite polygon horizon, since at its last step the actual time tends to that horizon. At any fixed finite horizon, the site $z_\delta$ remains live up to that horizon for all large indices on the representation. Indeed the limiting chordal slit avoids $z$, and the retained polygon contains a neighborhood of $z$ by kernel convergence and monotonicity.

The first traversal near $z_\delta$ requires a fresh query nearby no later than that triangle. All its vertices in this compact interior patch have to be newly or previously queried by the end of the step. Conversely a nearby query has the path in that triangle within one spacing. Thus first entry times are squeezed between those for slightly larger and smaller disks, allowing an elementary step. The initial charts and inverses converge on the relevant compact sets. For almost every radius there is almost surely no ambiguity of first contact, since the pathwise first-passage times are monotone in radius and have at most countably many discontinuities. The infinite-time tail cannot add spurious contacts in a compact interior patch, by the uniform compactified SS convergence and escape of the limiting chordal path to infinity. These arguments give the claimed ordinary stopped convergence, including the marked maps by (N4).

On the record event the Radon–Nikodym multiplier for conditioning on eventual query is exactly
$$
              \frac{\Pr(I_{z_\delta}=1\mid\mathcal F_T)}
                   {\Pr(I_{z_\delta}=1)} .
$$
A successful test always has this record. The multiplier is bounded by $C_r$ by the wall distance at the record and [(H16)](survival.md), using [(G1)](profile.md) at the initial site. It converges with the stopped state to the ratio in (R5a) by (G1), (H4) and kernel convergence. Giving it value zero on failure and testing against bounded continuous functions proves convergence of the conditioned stopped histories to the two-sided law at $\sigma_r$.

## 2. Passing to the actual query

Under the conditioned law, for small fixed $R$ and $0<r\ll R$ the chance that the portion from $T$ through testing leaves $B(z_\delta,R)$ is at most
$$
                       C (r/R)^c                                  \tag{R5b}
$$
for sufficiently small $\delta$. Divide [the detour estimate (F1)](far.md) by the initial probability, comparable to $\sqrt\delta$ by (G1). This works with triangles, including the test triangle. If extending to the exit from the shrinking disk as in the statement, that extra portion stays within the fixed disk too. Thus ordered path convergence follows by truncation, since the appended portion in the initial chart has diameter $O(R)$ and the limiting rooted path is continuous at the terminal point.

For the marked state we supply a separate argument. Fix $o$ as in the statement, mapping the retained polygon at $T$ onto the disk centered at $o$ in the sense that $o$ goes to zero and the derivative is positive. For arbitrarily small fixed error probability, its physical conformal radius at $o$ is bounded below by a positive constant, and the images of the two marks are separated on the circle by a positive constant, for all sufficiently small admissible $r$ and then sufficiently small $\delta$. This follows from §1 and the corresponding almost sure properties at the terminal slit. The conformal radius is also bounded above by a constant by monotonicity from the initial domain.

Off the exceptions in (R5b), the new trace and explored triangles from $T$ form a connected set in the closure of that polygon of physical diameter at most $2R$, containing its tip. By the connected-set estimate of [setting §3](setting.md), in the disk chart they lie within $C R^c$ of the tip image. The estimate uses a wall point in the set and the lower bound on conformal radius. The complement of that cap in the disk remains connected to the target, so pockets filled by the polygon rule are also confined to the cap. The center survives.

Such a perturbation changes the disk transition map and its inverse by $o(1)$ on compact subdisks and the two boundary marks by $o(1)$ as $R\to0$. Indeed map the disk to the half-plane sending the tip to zero and the center to $\mathrm i$. Map out the cap-sized hull hydrodynamically. The new tip has real image $O(R^c)$ by [the half-disk estimate](corridor.md). The old target away from that cap moves by $o(1)$ in the circle metric, by the same estimate, including a target near infinity. The map and derivative at $\mathrm i$ tend to the identity data by the capacity bound and Herglotz integral. Recenter and restore positive derivative. This gives the asserted marked comparison. In physical coordinates the inverse maps on compact subdisks have bounded derivatives by distortion at $o$. These normalized disk maps and circle marks specify marked kernel convergence, equivalently one can pass to half-plane charts with tip zero, target infinity and the image of $o$ of modulus one.

Take $R$ small to control that perturbation, and then $r$ small compared with $R$ and $\delta$ small compared with $r$. Together with §1 this proves joint convergence through the test. The additional points are interior to the limiting slit domain almost surely, hence eventually live on a converging representation.
