# Natural time from end to end

## 1. Hypotheses and result

Use [the notation of the interior theorem](interior.md). Assume $D$ is a bounded Jordan domain and the inverse marked charts $(F^\delta)^{-1}$ converge to $F^{-1}$ uniformly on the closed half-plane compactified by infinity. Charts are normalized as in the marked kernel convergence of that theorem. For example, marked uniform Jordan convergence suffices by Radó's theorem with a consistent choice of scale.

Let $a_\delta(t)$ be the area within distance $t$ of the polygon boundary, counting both sides. Assume
$$
          \lim_{s\downarrow0}\limsup_{\delta\downarrow0}
          \sum_{\substack{t\ {\rm dyadic}\\ \delta\le t\le 4s}}
                            a_\delta(8t)t^{-1/2}=0.                \tag{N6}
$$
This includes uniform bounds $a_\delta(t)\le C t^{2-b}$ for $\delta\le t\le1$, $b<3/2$. In particular Hausdorff error $O(\delta)$ to a rectifiable Jordan boundary suffices for (N6), by covering the latter with $O(1/t)$ balls. Boundary control is only needed in this section.

Give every traversed triangle duration $\delta^{3/2}/k_L$, interpolating along its dual path. Here $k_L$ is [the constant in (N2)](interior.md) for the step mark in [length §1](length.md). Hold the path fixed after its last step. Then the path converges in law in uniform distance on the **whole** time axis, jointly with its duration, to chordal $\mathrm{SLE}_4$ in $D$ in $3/2$-dimensional Minkowski content time, also continued constantly after termination. All positive moments of duration converge. The equivalent convention of counting full crossed edges and the two terminal half edges at constant speed gives the same answer.

In the same convergence, the fraction of all steps that require no fresh random choice tends in probability to
$$
                       1-c_I/c_L\ \in (0,1/2).                    \tag{N7}
$$
Thus the query clock also gives the natural length after a different lattice normalization. We do not give numerical values for these constants.

## 2. Passing from the interior to the whole clock

Write $u=t/(1+t)$ for compactified capacity time. The capacity curves in physical coordinates converge in the uniform topology on $0\le u\le1$ by [SS Theorem 3.3](https://arxiv.org/pdf/math/0310210#page=8) and the assumption on inverse charts. Assign each step except the last to its outgoing edge at the crossing time, splitting half a unit to each incident site. Interior contributions are the additive version of (N2) for $L_z$, with time error at most a single unit in any prefix if a step is in progress. Original boundary contributions are negligible even in total, by packing at the smallest scale of (N6) and (L1). The last unit is negligible too.

To make the removal of the cutoff precise, use increasing continuous cutoffs with values in $[0,1]$ supported in $D$ and equal to one beyond distance $s$ from its complement. They can be taken to vanish up to distance $s/2$. Any mass missed is at distance at most $2s$ from the polygon boundary for fixed $s$ and all sufficiently small $\delta$. This uses Hausdorff convergence of boundaries and of closed domains. All the above omissions taken together, in normalized units, have vanishing $L^p$ norm in the double limit by [the wall estimate (L6)](cusp.md), for every fixed $p\ge1$. This applies simultaneously to every prefix by nonnegativity. The same argument applies to the query clock. The interior totals for any one fixed cutoff are uniformly bounded in every $L^p$ by [(M7)](moments.md) on finitely many interior patches.

It follows from (N2), first for finitely many cutoffs, that the limiting cutoff clocks are Cauchy in the same uniform-in-time $L^p$ norms. Indeed one can pass the bounds for differences to the limit by lower semicontinuity. Their increasing limit is integration of the full conformally weighted LR clock on $0<t<\infty$ by monotone convergence. This clock is finite almost surely by the total mass bounds and has no endpoint atoms. It is continuous, and strictly increasing on $[0,1]$ by [LR Theorem 1.1 and (1)](https://arxiv.org/pdf/1211.4146#page=4), since on every compact subinterval of $(0,1)$ the conformal weight is positive and continuous. Approximation by the cutoff clocks now gives joint uniform convergence in law of the two rescaled prefix counts and the capacity curve. Higher moment bounds give uniform integrability at every fixed moment order.

For full steps interpolate the accumulated time continuously and strictly increasingly within each step. This changes the prefix clock by at most one rescaled unit. Inversion is continuous at the strictly increasing continuous limiting clock, extending inverse values by one above the terminal time. Indeed a uniform vertical error $h$ traps the inverse between the limiting inverse at the two arguments shifted by $\pm h$, clamped to its domain. Composition with the capacity curve proves the asserted convergence. Different monotone interpolations within a triangle give a spatial discrepancy of at most its diameter. A shift in placing half steps at either end changes the cumulative clock at any point by at most a bounded number of rescaled steps. Finally the two counts converge after multiplication by $\delta^{3/2}$ to $k_L$ and $k_I$ times the same almost surely positive duration. This proves (N7) by [(L5)](length.md).

## 3. Ordinary Euclidean content including the ends

Here we verify that the finite time just obtained is also the limit of ordinary rescaled tube areas, including for arcs touching the endpoints. This extra point matters for rough boundaries. Write $a(t)$ for the corresponding two-sided area for $\partial D$. Hausdorff convergence, (N6) and Fatou's lemma give
$$
                   \sum_{0<t\le1,\ t\ {\rm dyadic}} a(4t)t^{-1/2}<\infty .
                                                                    \tag{N8}
$$
Indeed at each fixed $t$ the tube is eventually contained in the approximating $8t$ tube. In particular $a(C\epsilon)/\sqrt\epsilon\to0$ for every fixed $C$.

We need a uniform version of a half-plane bound. If $B$ is a square of side at most one in $\{\operatorname{Im}z\ge1\}$, put
$$
          J_r(B)= e^{r/2}\int_B
                   {\bf1}_{\{\operatorname{dist}(z,\gamma)<e^{-r}\}}\,dA(z).
$$
Then $\|\sup_{r\ge0}J_r(B)\|_2\le C$ **independently of horizontal position**. In fact fix $h=1/20$. [LR Theorem 3.2, (26)–(27)](https://arxiv.org/pdf/1211.4146#page=21) bounds the second moment of $J_r-J_{r+h}$ by $C e^{-\beta r}$ on integrating the kernel $|z-w|^{\beta-2}$ over the pair of squares $B\times B$. Sum the norms at $r=jh$ starting with $J_0\le1$. Intermediate radii cost a factor $e^{h/2}$ by monotonicity of tube area.

Tile $D$ by Whitney squares $Q$ of side $l$ with distance to the boundary between $4l$ and $C l$ (take maximal dyadic squares satisfying the lower bound). The preceding estimate gives
$$
  E\sup_{0<\epsilon<l}
         \epsilon^{-1/2}
         \big|\{z\in Q:\operatorname{dist}(z,\Gamma)<\epsilon\}\big|
                     \le C l^{3/2}.                               \tag{N9}
$$
Indeed scale the half-plane chart by a positive constant so that the center of $Q$ has image at height one. By Koebe's theorem and distortion on the $l$-neighborhood of $Q$, image heights are comparable to one there and the derivative is comparable to $1/l$. A further absolute dilation places the image of $Q$ above height one in a bounded number of squares as above. Points counted on the left map within $C\epsilon/l$ of the half-plane trace, which has unchanged law under these dilations. Change area by the factor $O(l^2)$ and apply the estimate for $J$ when $C\epsilon/l\le1$. Use the trivial area bound otherwise.

The number of such $Q$ of side $l$ is bounded by $a(C'l)/l^2$, so the random suprema in (N9) are almost surely summable by (N8). For centers of tubes outside $D$ or in squares $l\le\epsilon$ their entire contribution is bounded by $a(C''\epsilon)/\sqrt\epsilon=o(1)$. For the other centers close to the boundary the tail of the summable series tends to zero, uniformly for **all** subarcs. Thus short initial and terminal subarcs, which lie in arbitrarily thin wall layers by continuity, have arbitrarily small upper limiting rescaled tube area. For any compact interior subarc LR Theorem 1.1 and its conformal change of variables (1) identify the actual limit with the clock increment. For an arc meeting the ends, sandwich by an interior truncation and the union of that truncation with the omitted tails. Continuity of the clock gives the asserted equality, simultaneously for all arcs. The single endpoints themselves have zero content.

The examples in [cusp §§1–5](cusp.md) explain why a wall hypothesis cannot be omitted from this general statement.
