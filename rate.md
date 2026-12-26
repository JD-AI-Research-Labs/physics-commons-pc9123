# Power error for the one-point law

For the two marks in [(G1)](profile.md) we obtain the stronger estimate
$$
      E_D X=S^{-1/2}\sin(\pi h_D(z))\big(c_X+O(S^{-\alpha})\big)
                       \qquad(\alpha>0).                          \tag{G3}
$$
This is uniform in the initial polygon. The exponent is not optimized. The proof uses the fixed-precision alignment of [fixed.md](fixed.md) and the decreasing cost with depth in [patch.md](patch.md). In particular we do not infer (G3) just from an unquantified approach to the extrema.

## 1. Reaching a common patch with a fixed loss of scale

Fix $\epsilon>0$ small and start with two polygons of radii in $[R/4,R/2]$ and both harmonic masses at least $\epsilon$ in each. Translate the lattice sites to the same point. Fix $d>0$ small independently of $R$. We detail a sequence of comparisons whose good events have probabilities bounded below by positive constants depending on $d$ and the fixed choices, **uniform in $R$**. Every scale at which a success is required will be between positive constant multiples of $R$. The constants may be very small.

First use the two tilted laws in [radial.md](radial.md), stopping at common radius $N=R/M$ for a large fixed $M$. For any prescribed compact subdisk and tolerance we can require that the inverse disk maps differ by at most that tolerance times $N$ on the subdisk, the tip and target angles differ between samples by at most the tolerance, and both harmonic masses in both samples are as close to $1/2$ as desired. Here choose $M$ after the tolerance. Indeed the proof in radial §§1–3 applies with $T$ bounded by $\log M$ and all $R^{\delta/2}$ density losses replaced by constants depending on $M,\epsilon$. The errors of comparison on a fixed compact subdisk after dividing by $N$ are $o_R(1)$ for fixed $M$. The common terminal part in §4 has length $K=\log(M/4)-1$. Before it the two time lengths are in $[1,2]$. Thus the remaining discrepancy from the old maps on $|w|\le1-\eta$ is $O(e^{-K}\eta^{-4})$. The terminal interval about $\pi/2$ has probability bounded below for all sufficiently large $M$. All good properties here may be tested on the discrete outcomes.

Use the half-plane charts of profile §2 with the site at height 10. By the same compact distortion argument, for any fixed sufficiently large parameter $A$ this gives (J3) on the good pairs and the sites arbitrarily close to $10i$ in the two charts. Indeed $B_A(a)$ is a fixed compact and the choice of $M$ comes last. The scale $L$ in the first chart is comparable to $N$ by absolute constants.

Next use ordinary joint continuations on each good pair, with the fixed-$A$ version of profile §3. They can be stopped on a common success with these properties:

* In both samples the same physical disk $B(z,D)$ of radius $D=c_* N$ was interior at the beginning of the two recent histories, for an absolute $c_*>0$. Queries since then agree in that disk, with identical colors and physical positions. The tips agree as oriented edges.
* With $N'=|p_1'(10i)|$ in the post-alignment chart, put $t_0=d N'$. We have $N'\asymp N$ with **absolute** comparison constants. Both sites are live, with nearest wall vertices and tips at distances in $[t_0,t_0+O(1)]$, and the tips connect locally to the site inside $B(z,2t_0)$. Both harmonic masses in each sample exceed an absolute constant.

Here is a verification of the quantitative choices, including the stopping convention. Take the initial angular tolerance sufficiently small depending on $d$. Make the first short alignment in [fixed §2](fixed.md) with time and driver cap small enough that the sites in the new charts are within $d/10^4$ of $10i$. By the centered Loewner equation on this fixed compact the displacement is bounded by the cap plus a constant times time. The derivative scales stay comparable there by absolute constants. Require the alignment to be eligible with positive probability, then use the child join in $p_j(\lambda\cdot)$ with $\lambda=A^{-\gamma}$, guaranteed at large physical scales by fixed §3. Take the first extension to $h=b^3$ of [join §2](join.md). These steps cost positive constants. The unmatched changes are far from the site and confined as in profile §3. In particular the common physical disk above exists by Koebe at the two sites, taking the post-alignment polygons as the start of the histories.

Use a tube about the vertical slit through height 11 as in profile §3, with tolerances $d/10^4$ above height 2 and with $h$ sufficiently small depending on $d$. The first marginal probability is bounded below independently of sufficiently large $A$ as the physical scale grows. The radial exclusion at cutoff $\lambda^{1/2}$ costs $O((\lambda^{1/2}/h)^c)+o_R(1)$ by (U1). The angular exclusion at aperture $A^{-\tau}$ costs $o_A(1)+o_R(1)$ by the log-gap argument there starting with gaps at least $ch$ and fixed capacity horizon. The error of identical continuation by (E3) is $O(b\lambda^{1/2})+o_A(1)+o_R(1)$ by fixed §3. Thus **conditionally after reaching the intermediate height**, these costs can all be made smaller than half the tube probability. They need not be smaller than the earlier child success probability. This permits first choosing $b$ sufficiently small after $d$, then $A$ sufficiently large, then the radial precision and $M$, then $R$ sufficiently large.

Stop just before the first closed triangle meeting the **open** physical disk of radius $dN'$ about $z$. This is a joint test on the common path. All the tubes can be required only through the stop, using the longer crossing for a probability lower bound. Near $10i$ the first map differs from its affine approximation by $O(d^2 N')$ on chart distances $O(d)$, with an absolute constant. Thus the stop is within $d/100$ of $10i-id$ in the first chart, taking $d$ small first. Indeed at the first contact the horizontal displacement is at most $d/10^3$ from the site, and before reaching the site height the tube must enter the disk. In the second chart the same condition with the margins of [mouth §1](mouth.md) holds by (A3) with $A$ sufficiently large. The proof of (Q1) uses only the individual tube and scale bounds, so fixed sufficiently small chart errors are allowed. The old wall colors seen by the two transverse walk routes give the absolute lower bounds. No triangle has previously entered the disk. It stays in the retained component through the approach, since it is connected to the region above the tube towards the target. For instance in the first chart the upward ray from the site is untouched, and the same holds in the second chart by the height margin. The incoming edge of the imminent triangle gives the asserted distance bounds and its interior connects to the untouched ball within twice its radius. Boundary contact alone does not affect the open ball. This proves both properties with all constants in the hypotheses of (J4) independent of $d$.

## 2. Passing a contraction to the original pair

Use the oscillation $\omega$ in patch. By (J4), on a good stopped pair the two quotients differ by at most
$$
       C_d R^{-a}
          + C d^a \sum_{j\ge0} 2^{-aj}\,
                        \omega\big(\max(s_*,\,\kappa R2^{-j})\big). \tag{G4}
$$
Here $s_*$ is a fixed large cutoff, $\kappa=\kappa(d)>0$ can be made smaller as necessary, and **$C,a$ are independent of $d$**. Indeed $t_0/D\le C d$ and $t_0\ge c(d)R$ on success. Use monotonicity and extend only by nonnegative terms after the last scale. We may assume $\kappa<1/10$ and that all successful final radii exceed $10\kappa R$.

For clarity we describe how to use this estimate with genuine probability laws. At any starting state $x$ with positive weight, running to radius $r$ below the current radius gives
$$
               Q(x)=E^{W_r} Q(x_r)+O(r^{-a})                     \tag{G5}
$$
by (H7), boundedness and the continuation property, decreasing $a$ if necessary. Only live states of radius at least $r/2$ occur under this tilt for large $r$. This applies separately to the two initial radial descents to $N$. After their good outcomes we used ordinary coupled prefixes. Complete each marginal freshly through the first descent to $r=2\kappa R$, taking that descent in the full marginal path if it was already reached. On every successful pair the descent is still ahead by monotonicity.

In each marginal law tilted at $r$, the submeasure from the successful prefix pairs is obtained on their joint sublaw by multiplying by the conditional expected terminal weight in that marginal divided by the original expected terminal weight for that marginal. This is simply disintegration of the completed law. Both multipliers on success are bounded below by a common positive constant by (H7) and the success properties. The conditional tilted expectations of the two terminal quotients on those pairs equal the two current quotients up to $O_d(R^{-a})$ by (G5). We can thus retain a common fixed fraction of the successful sublaw in both tilted marginals and compare those conditional expectations using (G4). All residual probability contributes at most its mass times $\omega(\kappa R)$ to the difference. This argument needs no optional stopping at a joint success event seen by only one explorer.

The same splitting works one step earlier on the good outcomes of the radial coupling to $N$, now already under those two tilted laws. Finally for two arbitrary starting states with $S\ge R$, first apply (G5) to radius $R/2$ in each. By (H5) and (H15), for small fixed $\epsilon$ both states then meet the initial requirements of §1 with probability bounded below under a product coupling. Again use the trivial oscillation bound on the remainder. By thinning the successful sublaws to fixed smaller masses if necessary, the product of the retained fractions is a constant $p=p(d)>0$ independent of $R$ and of the original states. Therefore for all sufficiently large $R$,
$$
  \omega(R)\le(1-p)\omega(\kappa R)+ C_d R^{-a}
       +p C d^a\sum_{j\ge0}2^{-aj}
                      \omega\big(\max(s_*,\kappa R2^{-j})\big).
                                                                    \tag{G6}
$$
Here $\kappa$ can be reduced once for all comparisons, including overshoots, and the cutoff requirement is understood only on the scales where the formula is used.

## 3. Iteration

Choose $d$ so small that $C d^a\sum_{j\ge0}2^{-aj}<1/2$ in (G6). After fixing $p,\kappa$ choose $0<\alpha<a$ so small that
$$
             \kappa^{-\alpha}\left(1-p+
                 p C d^a\sum_{j\ge0}2^{-(a-\alpha)j}\right)<1.
$$
This is possible by continuity at zero. Multiply (G6) by $R^\alpha$ and take the supremum up to any finite upper scale, using boundedness on the initial compact interval above $s_*$. The strict inequality absorbs the supremum on the right, giving a uniform bound independent of that upper scale. Since $c_X$ lies between both extrema at every radius, this proves (G3).
