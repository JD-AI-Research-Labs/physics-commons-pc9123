# A harmonic explorer viewed from a lattice site

## 1. The cell test and the live component

Use the triangular lattice $\mathbb T=\mathbb Z+e^{i\pi/3}\mathbb Z$ of unit spacing, or its hexagonal dual. We follow [Schramm and Sheffield, §§3.1–3.2](https://arxiv.org/pdf/math/0310210#page=5), abbreviated SS. A state consists of the open interior $D$ of a simple triangular-lattice polygon and two distinct boundary edge midpoints $a,b$. The boundary vertices on the counterclockwise interval $(a,b)$ are black, the others white. The next triangle at $a$ has opposite vertex $y$. If new, assign it black with probability $q=h_D(y)$, the probability for triangular simple random walk to hit black at first reaching the boundary. Otherwise use its existing color. Draw the interface through the triangle, leaving across the side joining different colors. Iterate towards $b$.

We use the marked remaining polygon as in SS Remark 3.2. Removing the triangle from the current polygon gives a new Jordan polygon or several components bounded by old arcs and sides of the triangle. In the case of two remaining components the third vertex was already on the wall. Only the component toward $b$ can have both colors. The boundary of every discarded region has one color, since the incident new side is monochrome and the old arc has no remaining change. If the third vertex is new, the two new sides just replace the side at $a$. A step through a triangle all of whose colors are known might require no new coin toss.

Fix an interior site $z$. Being **tested** means that the explorer ever queries its color. This is equivalent to passing along an edge of the dual hexagonal cell about $z$. At first query the outgoing side joins $z$ to the opposite color, hence the subsequent dual edge borders the cell. Conversely traversing such an edge requires the color of $z$. A full dual edge is present because $z$ started in the interior.

Write $h=h_D(z)$, and after each step keep the new harmonic value at $z$. On discarding its component or testing $z$ freeze at the determined color there, white zero and black one. Call the state live up to this freezing. The values form a bounded martingale ending in $\{0,1\}$ (SS Lemma 3.1). On a new query put
$$
      p=\Pr_z(T_y<T_{\partial D}),\qquad \xi=\mathbf1_{\{y\text{ black}\}} .
$$
Each of the two colors is adjacent to $y$, so
$$
       \tfrac16\le q\le \tfrac56,\qquad
       h'-h=p(\xi-q),\qquad
       E[(h'-h)^2\mid D]=p^2 q(1-q).                             \tag{H1}
$$
This follows by stopping the walk when it first reaches $y$ or the old boundary. On a previously colored vertex the change is zero. In formulas conditioning on $D$ includes the marks and all past exploration data.

## 2. A pathwise comparison with the killed Green function

For a live state put
$$
           L_D=G_D(z,z),\qquad
           G_D(x,v)=E_x\sum_{j<T_{\partial D}}\mathbf1_{\{X_j=v\}},
$$
for triangular walk $X$. Always count time zero. On freezing, keep the Green function in the discarded component if $z$ remains an interior site there, and use zero if $z$ has been tested. Stop making updates then. Write $L=L_D$. On each new query,
$$
       L-L'=p^2 G_D(y,y),\qquad 1\le G_D(y,y)\le3.                 \tag{H2}
$$
Indeed killing at $y$ subtracts $p G_D(y,z)$ from the diagonal entry. By reversibility $G_D(y,z)=G_D(z,y)=pG_D(y,y)$, and the walk from $y$ has at least two neighbors on the old wall. On steps using only known vertices both the Green function and the harmonic value remain unchanged. The triangular graph of interior sites in the remaining physical components is exactly the old one after deletion of the new vertex, if any. This also covers a deterministic step whose triangle has all vertices on the old wall.

For any stopping rule through freezing, (H1)–(H2) give
$$
       E\sum p^2\le C h(1-h),\qquad E(L_{\rm start}-L_{\rm end})\le C h(1-h).
                                                                       \tag{H3}
$$
Use $p=0$ at deterministic steps. The sum of expected conditional variances is at most the initial conditional variance of the terminal color. These bounds hold conditionally after every history. They will control costs even when one color has arbitrarily small harmonic measure.

## 3. Uniform planar estimates

Let $S=S(D,z)$ be the conformal radius and $\phi:D\to\mathbb D$ the map sending $z$ to zero. Then $S/4\le\operatorname{dist}(z,\partial D)\le S$. For $S$ sufficiently large and absolute $c>0$ the following estimates hold uniformly, without any restriction on the directions of the marks,
$$
 \begin{aligned}
   L_D&=c_{\mathbb T}\log S+C_{\mathbb T}+O(S^{-c}),\quad c_{\mathbb T}>0,\\
   h_D(v)&=\omega_D(v;(a,b))+O(S^{-c})\qquad (|\phi(v)|\le 3/4),\\
   p&\le C S^{-c},\qquad
   \operatorname{diam}\phi(T)\le C S^{-c}
                       \quad\text{for the triangle }T\text{ at }a.     \tag{H4}
 \end{aligned}
$$
Here $\omega$ denotes Brownian harmonic measure. If the next state is live, then
$$
                   0\le \log(S/S')\le C S^{-c}.                      \tag{H5}
$$
Indeed the chart of the original triangle lies inside a ball of radius $C S^{-c}$ around a circle point. The open part of the disk outside that ball is connected, so the component containing zero contains the concentric disk of radius $1-C S^{-c}$. Use monotonicity of conformal radius.

For completeness we prove (H4).

**Exit and angle estimates.** Work in units of $S$, with $z=0$, mesh $\lambda=1/S$. For a wall point $w$ a walk starting within distance $l$ of $w$ reaches distance $d$ before killing with probability at most $C(l/d)^c$ for $d\ge l\ge\lambda$. A walk starting beyond distance $d$ reaches distance $l$ of $w$ before killing with the same bound. These statements also hold for Brownian motion. Use disjoint fixed-ratio annuli about $w$. At scales larger than a fixed mesh multiple the unrestricted walk has uniformly positive chance to trace a loop winding around $w$ before continuing across such an annulus. For example from the middle circle first take a radial crossing of a narrow band, then follow that band around, crossing the first passage transversally in the same small rectangle. Use tubes of fixed positive relative widths with overlap and slack. The Brownian probability is positive by full support, and uniformity for walks follows by the invariance principle and compactness of starting directions. Crossing triangular paths have a common vertex. No winding loop of this kind can remain inside $D$. Iteration proves the estimates. The inward bound at the wall near $y$ proves the assertion about $p$.

Every compact connected subset of $\overline D\cap B(w,d)$ has image diameter at most $C d^c$ for small $d$. Indeed for an interior point of this set with image $\zeta$, put $s=1-|\zeta|$. Distortion and the quarter theorem give $s\le C\sqrt d$ and $\phi^{-1}(B(\zeta,s/10))\subset B(w,Cd)$. Brownian motion from zero in the disk hits that ball and then exits within angular distance $C s$ of $\arg\zeta$ with probability at least $c_1s$. Use uniform angle upon reaching radius $|\zeta|$, then the disk Poisson kernel. Select disjoint such angular intervals whose fivefold enlargements cover the projection of the set. The events are disjoint by their exit angles and their sum is at most $C d^c$ by the inward estimate. The projection is connected, proving the diameter bound in the open domain. For a compact set touching the boundary move its image slightly radially inwards first, using continuity of the closed-disk inverse. This proves the triangle bound.

**Comparing exit measures.** Start in $|\phi|\le3/4$. The starting site is a bounded distance from zero in scaled units, uniformly separated from the wall by distortion. Stop the walk within $l=\lambda^{1/4}$ of the wall or on leaving radius $M=\lambda^{-1/8}$. The latter event costs $O(M^{-c})$ in probability by the outward estimate at a wall point nearest zero. For any bounded harmonic function $f$ the change in expected value by this stop is at most
$$
                C\|f\|_\infty\,\lambda^2 M^2/l^4.
$$
Indeed until the stop each Taylor error is at most $C\|f\|_\infty\lambda^4/l^4$ by isotropy, opposite increments and interior derivatives. The expected number of steps is at most $C M^2/\lambda^2$ by the squared distance martingale.

At the near-wall stop choose a nearest wall point. With failure probability $O(l^{c/2})$ the walk thereafter stays within $d=\sqrt l$ of that point until exit. Thus the image of the exit has angle within $C d^c$ of the stopped angle, using the final connected path. The radial margin there is at most $C\sqrt l$. For any prescribed angle the probability of stopping near the wall within angle $\eta=C'(d^c+l^{1/4})$ of it is $O(\eta+\lambda^2M^2/l^4)$. Indeed apply the previous Taylor estimate to harmonic measure of the arc of radius $2\eta$. Its value at the stop on this event is bounded below by the Poisson formula, and its initial value is $O(\eta)$. Off the two exceptional intervals about the marks the discrete exit color is now fixed except on the failure event, and the harmonic measure differs from it by $O(\sqrt l/\eta)$. This proves the middle line of (H4).

For starting site zero we can likewise compare the expectations of the logarithm of the exit radius. Truncate the boundary data $\log |w|$ above at $\log(2M)$, with lower bound $-\log4$. The discarded tails for either walk or Brownian motion are $O(M^{-c})$ by integration of the outward bound. The truncated data are uniformly Lipschitz on the wall. Apply the Taylor estimate to their harmonic extension and the same near-wall estimate to both processes starting at the stopped point. This gives a difference bounded by
$$
 C\left[d+(1+\log M)(\lambda^2 M^2/l^4+M^{-c}+l^{c/2})\right]
                          =O(\lambda^{c'})
$$
for some $c'>0$. The Brownian expectation of $\log|w|$ is zero by normalization, as follows from the mean value identity for the logarithmic modulus of $\phi^{-1}(\zeta)/\zeta$.

**Potential kernel.** In unscaled units the simple triangular walk potential kernel satisfies
$$
                a_{\mathbb T}(v)=c_{\mathbb T}\log |v|+C_{\mathbb T}
                                      +O(|v|^{-1/2}) .
$$
Here is one derivation. Use the Fourier integral of $(1-\cos(k\cdot v))/(1-\widehat P(k))$ with normalized measure on a reciprocal cell centered at zero, where $\widehat P$ is the average of the six step characters. The denominator vanishes only at the origin modulo periods and equals $|k|^2/4+O(|k|^4)$ there. Subtract $4/|k|^2$ from its reciprocal inside a fixed small disk. The remainder is bounded with integrable first derivatives there and has a bounded jump across the disk edge. Its oscillating integral is $O(1/|v|)$ by integration by parts. The radial singular part contributes a positive constant times
$$
            \int_0^{c_2|v|}(1-J_0(t))\,dt/t
                           =\log|v|+C+O(|v|^{-1/2}),
$$
by angular integration and the elementary Bessel bound $|J_0(t)|\le C t^{-1/2}$ at infinity. The integral gives $a_{\mathbb T}(0)=0$ and $(P-I)a_{\mathbb T}=\mathbf1_{\{0\}}$. Stopping at the boundary thus gives $L_D$ as the expected potential kernel of the displacement from $z$ at exit. The logarithmic comparison proves the first line of (H4).
