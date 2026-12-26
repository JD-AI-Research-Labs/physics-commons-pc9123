# Continuing the same lattice path

We give a quantitative form of locality for two explorers that already have a common tip. Small differences of the two transition probabilities cannot simply be summed over all the triangles. Here their **squares** are bounded by one Dirichlet energy increment.

Use [the chordal alignment](align.md) with $p_j$ the physical maps before two recent histories, and scale $\lambda=L^{-\gamma}$. In the first half-plane write $w=x+iy=p_1^{-1}(z)$, and use the analogous coordinate for the other polygon. The estimates below only require (A3) on the indicated enlarged region, the power mesh bound (D1) on each initial chart and scale there comparable to $L$ up to fixed factors. Write $\eta=L^{-\tau}$. All statements allow fixed factors in the radii and angles, by using slightly enlarged regions.

Suppose two histories have been sampled with the same current tip and oriented edge. Suppose all noncommon changes of color took place in $|w|\le b\lambda$ in their respective charts. Here $0<b<1/100$ may be a small constant chosen before sending $L$ to infinity. More precisely, off those disks the new colored sites agree, and all common additions outside the disks lie in
$$
                 y\ge \eta |w|,\qquad |w|\le C .                \tag{E1}
$$
This formulation allows a common segment to enter either disk. It suffices that the histories agree outside $b\lambda/2$ and obey (E1) there. The second chart need only obey the estimates up to fixed factors. A site newly colored in either history in the part of (E1) beyond $b\lambda/2$ is in the other original polygon by (A3), and its coordinate there differs by $o(y)$. Thus the assertion concerns the actual lattice sites.

For the next path stop just before it would test outside
$$
        s\lambda\le |w|\le C',\qquad y\ge \eta |w|,              \tag{E2}
$$
for $10b<s<1$, using the first chart for both. One may use the whole upcoming triangle for the test. Then the future histories up to this stop can be coupled identically except with probability
$$
                         O(b/s)+o(1).                            \tag{E3}
$$
The constant in the first term is universal, the other error can depend on fixed cutoffs. The same proof allows $s\lambda$ replaced by a larger inner radius $l\le1$, up to fixed factors, with error $O(b\lambda/l)+o(1)$. Stopping earlier, including at a shared physical crosscut, is allowed.

## 1. Energy identity

Keep the original polygon and ground the new sites at their assigned colors, including those along the traced portion. The harmonic values on the original lattice are exactly the current values, extended constantly over discarded components. This convention avoids comparing which pockets were swallowed. The successive triangles are determined by the oriented crossing edge and the color at the third vertex. In the region tested their trajectory agrees until a different random choice is made. Indeed every vertex there is interior to both original domains and all previously assigned sites there agree. If an edge separates opposite colors the unique triangle ahead is used, by the local rule. Known vertices require no random choice.

On a common subgraph let $d=h_1-h_2$ be the difference of the current discrete harmonic functions. It vanishes on all common assignments. Take the unnormalized Dirichlet energy, the sum of squared differences over unoriented edges. In a finite region with fixed boundary difference and the common assignments grounded at zero, $d$ minimizes energy. On a new common assignment at $v$ also ground $v$ at zero. With boundary difference held fixed the minimum increases by at least $|d(v)|^2$, since one neighbor of $v$ is grounded. This follows by orthogonality of the old minimizer to changes with zero boundary data. The same statement holds for nonnegative harmonic majorants with fixed outer data and zero values at all common assignments.

Below we use such a majorant $u$ for $|d|$, with boundary values independent of all future tests. If the region has other grounded vertices adjacent to its boundary we keep them at zero throughout. At each step impose the extra zero. By the maximum principle the new majorant applies to both signs of the new difference. It follows pathwise that the sum of the squared differences at query times is at most the initial-to-final increase of the minimum energy. This increase is bounded by the cost of using $(1-\chi)u$ as final competitor, where $u$ here is the **initial** majorant, $\chi=1$ throughout (E2), and $\chi$ vanishes near the region boundary. By orthogonality the cost is the energy of $\chi u$, which is precisely
$$
                      \sum_{v\sim v'} u(v)u(v')(\chi(v)-\chi(v'))^2.
                                                                   \tag{E4}
$$
Expand the square and sum the two remaining terms by parts using harmonicity wherever $\chi u\ne0$.

## 2. A majorant with small cost

Put $r_0=3b\lambda$. Work in the first coordinate in the region
$$
            r_0<|w|<L^{8\tau},\qquad y>L^{-8\tau}|w|.
$$
Use all sites in this set with their immediate outside neighbors as boundary. The whole region and boundary are in the common interior, with coordinate comparison (A3). All mesh errors referred to below are uniform for sufficiently small $\gamma$ and then sufficiently small $\tau$. We claim that at updates through (E2), the boundary difference on the inner circle is bounded by one, and on the two slant sides and outer circle by
$$
                           C L^{-5\tau}.                          \tag{E5}
$$
On a slant side at radius comparable to $r_0$ one has to include the possible effect of changes in the small disk. We give the precise bound below.

First the original two harmonic functions at these sites agree to $O(L^{-e/2}+L^{-c})$ by (A3), [setting (H4)](setting.md) and distortion. The physical inradii are large powers of $L$, by the quarter theorem and disk distortion since all the coordinates used have magnitudes and reciprocal heights at most $CL^{\gamma+17\tau}$. A change in one function is bounded by the probability of hitting an added site before the old wall. At the outer circle the probability of hitting a fixed disk in these coordinates is $O(L^{-8\tau})$ up to mesh errors, by harmonic measure of a real interval covering the disk with room on both sides. Indeed at any site in the disk the harmonic measure of that interval is bounded below. For sites arbitrarily close to the wall this last assertion follows directly from the near-wall angular estimate of setting §3 and the outward walk estimate. Equivalently, on first entering twice the disk, use a larger real interval. At sites of physical inradius at least $L^{1/2}$ use (H4). At the others a walk exits within $L^{3/4}$ of the site except for a power error, so the disk-chart angle estimate gives the same lower bound.

On the sides, to hit an added site satisfying (E1) or (E2), use a half-annulus in the chart centered at the real part of the starting point, with outer radius $c\eta |w|$. Such a site requires exiting that neighborhood. On its circular part the harmonic measure of the **outside** of the concentric real interval of half that radius is bounded below, including endpoint rounding by the preceding argument. At the starting site this measure is $O(L^{-8\tau}/\eta)$ plus a power mesh error. Its discrete version is harmonic until exit, so optional stopping bounds the hitting probability. The angular width lost on mapping a test at any of the stated positions to the unit disk is at worst another fixed power of $L^{-\gamma-17\tau}$, well above the near-wall errors by the order of choices. The possible changes inside $b\lambda$ require exiting the same neighborhood since $|w|\ge 3b\lambda$ up to rounding. These arguments apply also to the second chart, since the displacement in (A3) is a small fraction of the height. This proves (E5), including the small-radius part of the sides.

On the outer and slant boundary use the bound in (E5), on the inner boundary one. Ground the common assignments, giving them precedence over these data. Then throughout the region
$$
             0\le u(w)\le C\big(L^{-5\tau}+ r_0 y/|w|^2\big)
                           \quad (|w|\ge 3r_0).                 \tag{E6}
$$
Indeed the additional contribution from the inner circle is bounded by a constant times discrete harmonic measure in the original domain of $[-2r_0,2r_0]$, by stopping on the inner circle. At this circle that harmonic measure is bounded below. At larger distance use (H4) and the Poisson formula. Closer than $3r_0$ one may simply bound by one, or use the same estimate from $2.5r_0$ by changing the constant.

Take a cutoff supported in $|w|\ge 0.8l,\ |w|\le2C'$ and $y\ge\eta |w|/2$, equal to one throughout the test. On a radial octave at scale $x$ its gradient is $O(1/x)$ except in the two angular transition bands of width $O(\eta x)$, where the bound is $O(1/(\eta x))$. The radial part can be made constant except at the two ends. In summing (E4) one may use the corresponding area bounds for sums of squared increments. Each image triangle has diameter squared bounded by a constant times its area here by interior distortion, and its diameter is negligible compared with $\eta x$. Use disjoint interiors and enlarge the bands by that margin. Thus each octave contributes at most
$$
      C\left((r_0/x)^2 + \eta^{-1}L^{-10\tau}\right).
$$
In the narrow bands the extra factor $y/x=O(\eta)$ in (E6) is essential. Summation gives $O((b\lambda/l)^2)+o(1)$ as claimed.

Finally the relative entropy between the two laws stopped on leaving the test region is the expectation of the sum of the Bernoulli relative entropies along the first law's path, by factoring the path probabilities. They are at most a constant times the squared differences, since the probabilities at unknown vertices lie between $1/6$ and $5/6$. Known updates agree deterministically. Pinsker's inequality and maximal coupling now give (E3). Only the sampled histories through the stopping rule are needed to generate this coupling, so the remaining laws conditional on those histories can be generated afresh.
