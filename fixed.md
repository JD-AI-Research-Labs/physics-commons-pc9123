# Joining with fixed initial precision

Here we strengthen [the joining lemma](join.md) for a quantitative one-point result. The important change is that the required precision of the initial chart comparison is now **independent of the lattice scale**. We use four real Gaussian coordinates in [alignment](align.md), instead of two. This gives slack in the child estimate even if the required precision at the next invocation is unchanged.

## 1. Matching one derivative as well

Use exactly the two intervals in align §1. On the second interval let $Z_s$ be the reverse solution from $u\in\mathbb H$ at $s=T/2$, and write $J_s=\partial_u Z_s$. The real linear variations of the pair $(Z_T,J_T)$ under smooth Brownian shifts span $\mathbb C^2$ almost surely, for each fixed $u$. Indeed the first-coordinate kernel of the variation is $2J_T/J_s$, and the second is its $u$-derivative. We can multiply by a fixed invertible complex triangular matrix for each sample to reduce the two kernels to
$$
                P_s=1/J_s,\qquad P'_s=\partial_u P_s.
$$
Suppose $\operatorname{Re}(\alpha P_s+\beta P'_s)=0$ throughout, for some complex $\alpha,\beta$, allowed to depend on the sample. This is the only possible obstruction by continuity and completeness of the real shift basis. Differentiate in time using $\dot P_s=-2P_s/Z_s^2$. We get
$$
        \operatorname{Re}\left(
             (\alpha P_s+\beta P'_s) Z_s^{-2}
                         -2\beta Z_s^{-3}\right)=0.              \tag{J2}
$$
In this identity we may take any number of formal real derivatives in $Z_s$, keeping $P_s,P'_s$ fixed. To justify this pathwise, take covariation with the driving Brownian motion. For each of the separate real and imaginary coefficient processes the covariation is the time integral of twice that formal derivative, since $P_s,P'_s$ have finite variation and $dZ_s$ has martingale part $2\,dB_s$. Use a common subsequence of partitions giving almost sure convergence on rational times for all countably many derivatives of these finitely many coefficients. Thus taking a sample-dependent linear combination is valid after passage to these limits. A vanishing combination has zero covariation, so continuity gives the next identity throughout. This argument uses no stochastic integral with an anticipative coefficient.

Evaluate all these identities at $T/2$. Since $P=1,P'=0$ there, the real part of $\alpha(u+x)^{-2}-2\beta(u+x)^{-3}$ vanishes for real $x$ near zero. Adding the conjugate rational function gives a rational identity with possible poles at two distinct points $-u,-\bar u$. The principal part at $-u$ forces $\alpha=\beta=0$.

Apply the compactness, finite list and cube argument of align §1 to four columns. The maps of the Gaussian coefficients now have values
$$
           \big(f_j(\Phi(u)), f'_j(\Phi(u))\Phi'(u)\big)/L .
$$
The composition on value and derivative has invertible triangular differential with both diagonal entries $f'_j(\Phi(u))/L$, bounded away from zero on the fixed compact sets. Subtract the same constant from the first entries if necessary. The derivatives through order two are uniformly bounded there by analyticity and distortion, with the driving shifts in a bounded box. Cauchy estimates control differences through first order from uniform closeness of the initial physical maps on slightly larger compacts. Thus the same change of variables, omitting a thin boundary layer in each cube, gives **exact equality of both entries** on the commonly coupled continuum event. As there, for any fixed exceptional probability the required list, determinant lower bound and compact sets can be chosen uniformly over a compact set of inputs independent of the second interval. The change in coefficients and its derivative relative to the identity are of the order of the normalized map error on those compacts.

## 2. Two scale parameters

Write $L=|f_1'(i)|$ as before. Choose a large dimensionless parameter $A$ independent of $L$, and put
$$
       B_A(v)=\{w: |w|\le A^v,\ \operatorname{Im}w\ge A^{-v}\}.
$$
With the exponents of align, require
$$
             \sup_{B_A(a)}|f_1-f_2|\le L A^{-e}.                  \tag{J3}
$$
For each sufficiently small fixed $b$ as in join, for all sufficiently large **fixed** $A$ and then all $L\ge L_0(A,b)$, the conclusion of join holds with positive probability $p(A,b)$ independent of $L$. In particular the law at failure can still be stopped within the same bounded disks.

We give the changes needed for uniformity. First take $L\ge A^{C_0}$ for sufficiently large absolute $C_0$. Use $\lambda=A^{-\gamma}$ and $\eta=A^{-\tau}$. All error powers from the lattice in (D1)–(D2), including comparison of derivatives on the needed regions by Cauchy's formula, can now be made smaller than $A^{-10}$ in the half-plane by increasing $C_0$ and allowing the indicated polynomial losses for small imaginary coordinates. The failure probability is also negligible as $A\to\infty$. The bounds in reverse §4 concern the continuum Brownian motion alone, so they apply with $A$ in place of the large parameter there.

As in align §§1–2 and retry §2 allow initial discrepancy $C A^{-e}$ in units of $L$ on fixed compacts, and $C A^{-e+Cv}$ on $B_A(v)$ for small $v\le a/2$, with fixed constants. Use §1 above at the common input $u=Y(i\lambda)$, writing $Y=Z_{T/2}$ for the first reverse map. This costs shifts $O(A^{-e})$ on the fixed good sets. The proof of (A3) is unchanged with $A$ replacing $L$ in the error powers, rectangles and cutoffs. In detail the comparison of the two second maps costs $O(A^{-e+C(v+\sigma)})$ in (A4) coordinates using the integrated log-height bound. The first derivatives of the normalized compositions have this same difference bound on the segments to $u$. Their values agree at $u$. Divide the integrated error by the individual derivative times the height as in (A5) for $v=20\tau$, taking $v,\sigma$ small enough for all the input rectangles to fit inside $B_A(a/2)$ and for a final error $\le A^{-e/2}$. The physical factor multiplying both numerator and denominator here is $L$.

The strengthened estimate on the child rectangle is the key. For $z\in B_A(a)$,
$$
       |Y(\lambda z)-u|\le C\lambda^{3/2} A^{C(a+\sigma)},
             \qquad |Y'(i\lambda)|=\lambda^{1/2} A^{\pm\sigma}.
$$
This is distortion at $i\lambda$ and (B4). In particular all these inputs are in a fixed compact on the good sets. There the two normalized second compositions have bounded second derivatives and now agree through first order at $u$. Their value difference at $Y(\lambda z)$ is at most $C\lambda^3 A^{C(a+\sigma)}$ by Taylor's theorem. The actual child scale satisfies
$$
          \widetilde L=L\lambda^{3/2} A^{\pm C\sigma},
       \qquad L A^{-2\gamma}\le \widetilde L\le L A^{-\gamma}.
$$
Thus the child maps have discrepancy at most $\widetilde L A^{-e}$ on the **same** $B_A(a)$, since $a,\sigma,e\ll\gamma$. All these bounds absorb the power-small lattice errors above. The alignment succeeds with probability arbitrarily close to one by choosing the fixed good sets first and $A$ large next.

## 3. Uniformity of the induction

Here are details on using [join §2](join.md) and [retry](retry.md) with the two scales separate.

* Fix $b$, the intermediate height $h=b^3$, the number of attempts $K$ and their fixed time $T$ in the order of those proofs. In the gap estimates use the Brownian blocks in [corridor §4](corridor.md) with lower scale $\lambda/h$ and power cutoff $A^{-\tau}$. The number of blocks stays bounded since $\log(h/\lambda)/\log A\to\gamma$. The driver and triangle errors in the comparisons are now smaller than the required powers of $A$ by the choice of $C_0$. The Brownian small-ball lower bounds and the lower bound independent of small fixed $b$ in the first extension are therefore the same. The physical scales in (U1) are at least $cL A^{-2\gamma}$ for the child and comparable to $L$ at fixed heights. The return errors used there still vanish or have the same $O(b^c)$ bound.
* In [energy §2](energy.md) use the same angular and radial powers of $A$ in place of powers of $L$. All chart radii tested and their reciprocals are at most fixed powers of $A$. Physical inradii there are at least $c L A^{-C}$, so (H4) and the near-wall errors still suffice, increasing $C_0$ if needed. The sum in (E4) over the angular bands is $O(A^{-9\tau}(1+\log A))$. The radial part is unchanged. This gives the two extension probabilities of join with the same choices, uniformly for large $A$ and all $L\ge A^{C_0}$.
* Earlier attempts change the centered driver increments by at most $C_K A^{-e}$ outside the discarded events. With pauses for failed children the omitted times are $O_K(A^{-2\gamma})$. This is precisely the comparison of retry §2 with the new error powers. It gives the allowed initial discrepancies in §2 by a single distortion comparison over all previous attempts. The cumulative exponent loss is independent of $K$. Thus we can retain the same alignment success bound $1-1/(2K)$, first fixing the compact good sets for §1 accordingly.
* The construction at bounded physical scale in retry §1 needs only sufficiently small fixed differences of maps on finitely many compact sets after division by $L$, for the fixed choices of tube width, bends, height and driver cap. To see the order of choices, if the construction failed for arbitrarily large $A$ and $L\ge A^{C_0}$, then the comparison on every fixed compact would tend to zero and the mesh in those charts would tend to zero. This is exactly the sequential compactness test for the geometric prescription and the driver bound in that proof. Fixing $A$ sufficiently large thus gives a positive uniform lower probability on every bounded interval of physical scales above $L_0\ge A^{C_0}$ by the finite number of forced choices bounded there.

Finally **keep $A$ fixed** in all descendants. Start with the bounded interval through $L_0 A^{2\gamma}$. At any larger scale the child has scale between $L_0$ and $L/2$ and satisfies (J3). The same thinning inequality $c_1(1-1/(2K))^K[1-(1-p)^K]\ge p$ for small $p$ now proves the claim by doubling physical scales. This completes the fixed-precision version.
