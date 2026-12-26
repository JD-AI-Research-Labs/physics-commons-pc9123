# Alignment at a much smaller scale

Here is a coupling of **prefixes** for the [harmonic explorer](setting.md). Nothing after the terminal triangle is sampled in deciding success. Coordinates are physical lattice units with the two domains in the same triangular lattice. Use maps $f_j:\mathbb H\to D_j$ with zero the tip and infinity the other mark, oriented so the boundary colors agree. Put $L=|f_1'(i)|$. Write
$$
          B(u)=\{z:\ |z|\le L^u,\quad\operatorname{Im}z\ge L^{-u}\}.
$$
We call the maps close when
$$
                 \sup_{B(a)}|f_1-f_2|\le L^{1-e}.                \tag{A1}
$$
In particular the derivatives at $i$ are comparable. The exponents can be taken in this order.

* Choose $\gamma>0$ sufficiently small relative to the absolute mesh and coupling exponents of [driver](driver.md).
* Choose $0<e\ll\gamma$, then $0<a\ll e\gamma$. Finally take $0<\tau\ll a$. All inequalities here with a fixed polynomial loss mean the later exponent can be made arbitrarily small relative to the earlier one. The number of such choices is finite.

Run in both charts to the first triangle endpoints at half-capacity time at least a fixed $T>0$. Denote the centered inverse maps of the two remaining polygons in physical coordinates by $p_j=f_j\circ G_j$, using (D2). Write $\lambda=L^{-\gamma}$. With a coupling we have the following conclusions with probability tending to one:

1. At the smaller scale, $\widetilde f_j(z)=p_j(\lambda z)$ satisfy (A1) with their own scale $\widetilde L=|\widetilde f_1'(i)|$, and
$$
              L^{1-2\gamma}\le\widetilde L\le L^{1-\gamma}.
                                                                   \tag{A2}
$$
2. Throughout
$$
              \lambda L^{-20\tau}\le |w|\le L^{20\tau},
           \qquad \operatorname{Im}w\ge L^{-20\tau}|w|
$$
the charts of the remaining domains agree to relative interior precision
$$
           |p_1(w)-p_2(w)|\le L^{-e/2}|p_1'(w)|\operatorname{Im}w .
                                                                   \tag{A3}
$$
In particular, on smaller such regions the same physical points have chart coordinates differing by at most $C L^{-e/2}\operatorname{Im}w$. This follows from Cauchy's estimate on an interior disk and the quarter theorem, or Rouché on the small circle. The assertion holds in both directions. The margin in the rectangle can be decreased by a fixed factor when making this translation.
3. Both original driver paths can be taken within $o(1)$ of one common $2B$ through the stop. One may impose any fixed positive upper bound on the absolute values of the drivers throughout, retaining a fixed positive probability. The initial hypothesis in this lemma can be weakened to $C L^{1-e}$ on $B(a/2)$ for any fixed $C$. This last detail allows retries.

## 1. Moving two real variables

Use the centered reverse maps in [reverse.md](reverse.md) to represent the inverse SLE maps at time $T$. The reverse Brownian motion is obtained by reversing increments on this fixed interval. We first make the **continuum** physical images of $i\lambda$ coincide exactly. We give the absolute-continuity detail of this step.

On $[0,T/2]$ in reverse time use the same Brownian motion. The common point $Z_{T/2}(i\lambda)$ is tight in the open half-plane as $\lambda\downarrow0$. For the imaginary part this follows from the estimate on $E t(s)$ in reverse §1 applied at height $v$, giving probability $O_T(v^2)$ of being below $v\ge\lambda$. For the real part use the Brownian maximum since its drift points towards zero. Hence for any desired exceptional probability we may work from a common point in a fixed compact subset of $\mathbb H$.

On the remaining interval write $\Phi(u)$ for the final reverse map, now acting on input $u$ at time $T/2$. For any fixed such input, derivatives of its value with respect to absolutely continuous Brownian shifts with smooth derivatives $v$ are
$$
             2\int_{T/2}^T v(s)
                       \exp\left(\int_s^T 2/Z_l^2\,dl\right)ds .
$$
They span the complex plane over the reals almost surely. Otherwise the continuous integrand takes values on one real line, necessarily the real line by evaluating at $T$. Logarithmic differentiation would force $\operatorname{Re}Z_l=0$ throughout that interval, an event of probability zero. The formula follows by differentiating the integral equation with positive imaginary part. Use a fixed countable smooth orthonormal basis for the real $L^2$ derivatives. For every fixed input some pair suffices almost surely.

For precision about uniformity, first restrict the Brownian path on the last interval to a compact set of arbitrarily high probability. The shifts on each finite list and the derivatives of the flow with respect to their coefficients up to order two are continuous, with bounds on compacts. The input ranges over a compact independent of these fresh increments. By open-set lower semicontinuity and a finite covering, a finite list suffices with arbitrarily high probability uniformly in the input, with a fixed positive lower bound on the largest absolute two-column determinant. Equivalently take a subsequence of bad inputs converging to one input and use the almost sure span there. Split off these independent standard normal coordinates and keep the residual path the same. Their sizes and the residual maximum can also be bounded off arbitrarily small exceptional sets. This decomposition follows directly by subtracting the orthogonal Gaussian projections.

In the resulting bounded coefficient box partition into small disjoint cubes. Given the input and residual, use on each cube a fixed pair of columns whose determinant stays bounded below on a neighborhood, ignoring cubes without such a pair. This loses arbitrarily little mass by the uniform second derivative bound and sufficiently small cubes. Multiplication by $f_j'(\Phi(u))/L$ preserves nonsingularity on these compacts by distortion. By (A1) and Cauchy's estimate, the two real maps $f_j(\Phi(u))/L$ of the coefficients differ by $O(L^{-e})$ in value and first derivatives there. In the second copy change just the chosen pair to solve for equality of these two images. The change and its first derivative relative to the identity are $O(L^{-e})$ by the inverse function theorem with the indicated uniform bounds. Omit a boundary layer of width $C L^{-e}$ so each change stays within its cube. The map is injective there since its difference from the identity is Lipschitz with small constant. Its Jacobian and the Gaussian density ratio are $1+O(L^{-e})$. Thus a common sublaw of the two coefficient distributions with the required matching has mass arbitrarily close to one. For example reduce the initial mass on all kept cubes by the same $1-O(L^{-e})$ factor and couple the residual laws arbitrarily. This proves the claimed coupling, with constants allowed to depend on a fixed exceptional probability. They can alternatively grow arbitrarily slowly by diagonal choice. In particular the two reverse drivers coincide up to $T/2$ and differ thereafter by smooth shifts of size $O(L^{-e})$ in first derivative on each fixed good set.

## 2. Interior estimates over the intervening scales

We give details to control points **between** the scales, since agreement on a single disk would not suffice. The following uses (B4) of [reverse.md](reverse.md), with a fixed arbitrarily small loss $L^\sigma$. All such bounds are unchanged for fixed $T$ by scaling. Write $Y(w)=Z_{T/2}(w)$ for the common first map. For $\lambda\le x\le1$,
$$
     \operatorname{Im}Y(ix)\ge L^{-\sigma},\qquad
                  |Y'(ix)|=x^{1/2} L^{\pm\sigma}.
$$
Here and below the notation $L^{\pm u}$ allows a multiplier between $L^{-u}$ and $L^u$ up to fixed constants. The bounds hold simultaneously off probability tending to zero. They also hold on fixed compact multiples at the two ends of the interval. Use distortion from $ix$ to $w$, with $x=|w|$ clamped to $[\lambda,1]$. If $|w|/x$ and its reciprocal are at most $L^v$ and $\operatorname{Im}w/|w|\ge L^{-v}$, the costs are polynomial in $L^v$, by the disk distortion theorem with pole $ix$ and Schwarz–Pick for height. Thus
$$
 \begin{aligned}
     |Y(w)|+1/\operatorname{Im}Y(w)&\le C L^{C(v+\sigma)},\\
     |Y'(w)|&=x^{1/2}L^{\pm C(v+\sigma)},\\
     |Y(w)-Y(i\lambda)|&\le C x^{3/2} L^{C(v+\sigma)}.          \tag{A4}
 \end{aligned}
$$
For the last bound integrate on the imaginary axis and use the growth theorem about $ix$.

Let $\Phi_j$ be the two second maps. On the sets in (A4), and on straight segments to $Y(i\lambda)$, they and their derivatives and reciprocal derivatives are bounded by $C L^{C(v+\sigma)}$. The images stay in a rectangle of the same form by increasing height and the bounded driver. The difference of the two maps and of their first derivatives is at most $C L^{-e+C(v+\sigma)}$. Indeed growth of a perturbation costs a power of reciprocal initial height, since the integral of $2/|Z|^2$ equals the log height change. For two inputs use the arithmetic mean of their two integrals to bound the absolute coefficient $2/|Z_1 Z_2|$ in the difference equation. Use Cauchy's formula for the derivative estimate. For $v=20\tau$ and $\sigma$ sufficiently small all needed images therefore lie in $B(a/2)$ with room to spare. By (A1) the derivative of $f_1\Phi_1-f_2\Phi_2$ (compositions) is bounded by $C L^{1-e+C(v+\sigma)}$ there. Its value at $Y(i\lambda)$ is zero. Integrate along the segments in (A4). We obtain
$$
 |f_1\Phi_1Y(w)-f_2\Phi_2Y(w)|\le C L^{1-e+C(v+\sigma)}x^{3/2}.
                                                                   \tag{A5}
$$
The individual derivatives have modulus $L^{1\pm C(v+\sigma)}x^{1/2}$ by distortion. These estimates give (A3) for the continuum maps.

For the whole child rectangle $\widetilde B(a)$ in (A1), use $w=\lambda z$ with $|z|\le L^a,\ \operatorname{Im}z\ge L^{-a}$. The comparison of $Y(w)$ with $Y(i\lambda)$ and derivatives now costs $L^{Ca}$ using distortion directly at $i\lambda$. In particular these images stay in a vanishingly small neighborhood of $Y(i\lambda)$ since $a\ll\gamma$. Thus in the second maps only a fixed compact comparison is required on our good sets. The absolute discrepancy is at most $C L^{1-e+Ca}\lambda^{3/2}$, and the child scale is $L^{1\pm C\sigma}\lambda^{3/2}$. With $a,\sigma$ sufficiently small relative to $e\gamma$, these bounds imply (A1) for the child, with slack by a power.

Finally couple each discrete prefix conditionally on its Brownian path by [driver (D1)–(D2)](driver.md). The uniform absolute errors in the inverse maps and their derivatives before applying $f_j$ are at most $C L^{-c}$ on both regions above for a fixed $c>0$ independent of sufficiently small $\gamma$. The images used in $f_j$ stay in the rectangles just estimated, with polynomial losses that can be taken smaller than $L^{c/4}$. With $\gamma$ sufficiently small the resulting errors are negligible even relative to $L^{1-e}\lambda^{3/2}$. This proves all three assertions for the true discrete prefixes. The two Brownian marginal laws were preserved, so restricting to a fixed driver band can be done by subtracting the small exceptional probabilities from the Brownian small-ball probability.
