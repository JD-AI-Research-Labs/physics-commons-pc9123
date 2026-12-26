# The natural clock on interior sets

Work at spacing $\delta$ between adjacent sites with initial polygons $D^\delta$ and chordal charts $F^\delta:D^\delta\to\mathbb H$ taking the marks to $0,\infty$. Assume marked kernel convergence to a simply connected proper domain $D$ with chart $F$. Thus the maps and inverses converge locally uniformly in the respective open domains. No control of the perimeter is needed here. Use the actual path of [Schramm and Sheffield, §§3.1–3.2 and Theorem 3.3](https://arxiv.org/pdf/math/0310210#page=5), abbreviated SS, in the initial half-plane chart with capacity time $t$ (hydrodynamic coefficient $2t$). Include $t=\infty$ in the compactified time interval. Write $\gamma$ for the limiting half-plane $\mathrm{SLE}_4$, $\Gamma=F^{-1}\circ\gamma$ on $0<t<\infty$.

## 1. Statement

Let $0\le X_z\le C I_z$ be a local mark, where $I_z$ indicates a query of the originally interior site $z$. The mark is determined by the exploration within boundedly many lattice spacings of $z$. We require it to be readable from the past there if no further visits there occur, using a bounded partial value dominated by $C I_z$ on prefixes with $z$ already tested. For example restrict an additive count to the prefix. Assume that at live times with remaining conformal radius $S$ in lattice units its conditional mean is
$$
          (c_X+o(1))S^{-1/2}\sin(\pi h(z))                        \tag{N1}
$$
uniformly as $S\to\infty$, with $h$ the current discrete harmonic measure. These hypotheses apply in particular to $I_z$ and to [the half-count $L_z$ of incident crossed edges](length.md) once their one-point estimates are established. On discarding a site before its test the mark vanishes. At first query use for $t_z$ the actual capacity time of the end of the querying triangle. Set
$$
           \nu^\delta_X=\delta^{3/2}
                  \sum_{\text{tested } z}X_z\,\delta_{(t_z,z)}.
$$

Put
$$
         W_D^{\,c}(z)=\operatorname{crad}_D(z)^{-1/2}
                          \sin(\arg F(z)).
$$
The superscript refers to continuum harmonic measure. Write $a_4$ for the coefficient in the Euclidean Green function $G_{\mathbb H}(w)=a_4(\operatorname{Im}w)^{-1/2}\sin(\arg w)$ of [Lawler and Rezaei, Theorem 1.1 and the preceding conventions](https://arxiv.org/pdf/1211.4146#page=3), abbreviated LR. Thus $G_D=\sqrt2\,a_4 W_D^{\,c}$ by conformal covariance. Write $d\Theta$ for the natural measure in $D$, equivalently the $3/2$-dimensional Minkowski content clock on compact interior segments, with LR normalization. It is the half-plane clock weighted by $|(F^{-1})'(\gamma(t))|^{3/2}$ by [LR, equation (1)](https://arxiv.org/pdf/1211.4146#page=4).

Jointly with the SS convergence, as measures on $[0,\infty]\times D$ tested with compact spatial support,
$$
       \nu^\delta_X\ \Longrightarrow\quad
                 k_X\,d\Theta(t)\,\delta_{\Gamma(t)}(dz),
           \qquad k_X=\frac{2 c_X}{\sqrt3\,\sqrt2\,a_4}.           \tag{N2}
$$
This holds for any fixed finite list of such marks simultaneously. Prefix masses against continuous compactly supported spatial tests converge jointly as functions of capacity time with the uniform topology. The conclusion also holds if the local contributions to an additive mark are placed individually at their crossing times and positions. In particular with $X_z=L_z$ this gives the interior clock of the steps.

## 2. Compactness and the absence of atoms

On each fixed compact $K\Subset D$ the query masses $M^\delta(K)=\delta^{3/2}\sum_{z\in K} I_z$ have uniformly bounded second moments. Moreover for their spatial measures, with $0<\epsilon<1$,
$$
 \limsup_{\delta\downarrow0}
 E\iint_{z,w\in K,\ |z-w|<\epsilon} dM^\delta(z)\,dM^\delta(w)
                              \le C_K\epsilon^{3/2}.                 \tag{N3}
$$
Indeed at these sites initial wall distances are at least $c_K/\delta$ in lattice units. [The pair estimate (P1)](pair.md) bounds each off-diagonal probability by $C_K\delta/\sqrt{|z-w|}$ with distance now in physical units. Sum over lattice rings and use $I_z\le1$ on the diagonal. Equivalently one can use the summed estimate (M1) of [the walk Green function argument](squares.md) on squares of side $3\epsilon$ covering the near pairs with bounded overlap. The conformal radii are comparable to $\delta^{-1}$ on $K$ by kernel convergence.

Take a subsequential joint limit of the SS curves, the time-space query measures and the marked measures, using tightness on compact exhaustions. The square bounds imply uniform integrability of local masses. The spatial projection of the limiting query measure has no atoms by (N3), applying lower semicontinuity on open interior patches and letting $\epsilon$ decrease to zero. All marked measures are dominated by a constant times that query measure. They are supported on the graph of $\Gamma$ with no mass at $0,\infty$. Indeed the corresponding test points are within $O(\delta)$ of the physical path at their times, and the images of any given compact interior set stay in a compact subset of $\mathbb H$. Apply local uniform convergence of the initial charts and SS convergence in the compactified half-plane. In particular all these measures have atomless time projections on compact patches. These arguments can be made on an almost surely converging representation of the joint subsequence.

We will also use a separation observation. On any compact patch, if a tested site lies within $O(\delta)$ of the path at two times, their time difference in compactified coordinates tends to zero uniformly over such pairs. Otherwise a subsequential limit would give two different times of a single interior point on the simple $\mathrm{SLE}_4$ path. This proves the assertion about moving local additive terms, by tightness of the query masses and uniform continuity of test functions. It also shows that at any prefix with terminal time tending to $t$, the mass formed with the bounded partial values in §1 differs by $o_P(1)$ from the full marked mass of the sites already tested. In fact only sites visited locally both before and after the prefix can contribute to the difference. Their queries lie in a vanishing interval about $t$ and have vanishing total scaled mass by atomlessness. Weak convergence of positive measures with atomless time projection gives uniform convergence of prefix integrals on this representation, by a finite partition of the time interval. For signed test functions split into positive and negative parts.

## 3. Stopping polygons and the joint filtration

We give details about the two capacity conventions to ensure that the polygon used for a conditional expectation really has the desired limit. Let $t_j$ be the polygon capacities of [driver.md](driver.md), with coefficient $2t_j$, and $u_j$ the capacities of the actual SS path through the same triangles. For fixed $t<\infty$ stop at the first polygon endpoint $j=j(t)$ with $t_j\ge t$. Use the initial state at zero, and the final state if the rule fails before termination, a case with probability tending to zero. Then jointly with the curves,
$$
      u_{j(t)}\ \longrightarrow\ t,\qquad
      g^{\delta}_{j(t)} F^\delta-U^{\delta}_{j(t)}
                           \ \longrightarrow\ (g_t-W_t)\circ F          \tag{N4}
$$
where the notation on the right means composition with $F$. Here $g_t$ maps out the half-plane SLE hull and $W_t$ is its driver. The convergence of maps and inverses is locally uniform in the open limiting domains. In particular compact subsets of $D\setminus\Gamma(0,t]$ belong eventually to the retained polygon, in an almost surely converging representation.

Indeed $L=|((F^\delta)^{-1})'(\mathrm i)|/\delta\to\infty$. Include the interpolated drivers in the joint subsequence, using (D1) on fixed finite horizons. Their limits are continuous with the law of $2B$. For tightness one may interpolate the endpoint driver values linearly, since the mesh in time tends to zero and the supremum changes by $o_P(1)$ by (D1). For $j(t)$ one has $t_j\to t$, $u_j\le t_j$ by inclusion, and the polygon hulls remain in bounded disks on finite horizons by the same driver estimates. One can include their tight bounding radii in the representation.

For any further limit $s$ of $u_j$, the half-plane kernel of the retained polygons at $j$ is precisely $\mathbb H\setminus\gamma[0,s]$. The actual paths up to $u_j$ converge to that initial segment, so no neighborhood of an interior point of the segment survives. All explored triangles lie in a vanishing neighborhood of the segment in the initial chart, by the diameter bound in driver §1. Every compact subset off the segment connects to the exterior of the bounding disk by finitely many tubes avoiding the segment, since the limiting path is simple and otherwise off the real line. These tubes remain available, so filling pockets cannot remove that compact set. Hydrodynamic maps converge locally and their coefficients converge by kernel convergence for uniformly bounded hulls. For instance reflect outside the bounding disk. The reflected exterior maps normalized by $z+O(1/z)$ form a normal family there by the area theorem. The interior kernel theorem at a large imaginary base point identifies each limit with the unique map with this normalization, and the coefficients converge by the Laurent formula. Hence $s=t$. On the other hand the limiting driver gives these same maps by continuity of the Loewner equation on compact subsets, or by solving the inverse equation with positive starting height. Thus its value is the SLE driver $W$: first identify the maps at all rational times, then use continuity and $\partial_t g_t=2/(g_t-W_t)$ at sufficiently high imaginary points. These arguments prove (N4).

Let $\mathcal F_t$ record the limiting SLE and all limiting marked and query measures up to time $t$. At each rational $t$ the future driver increments remain independent Brownian increments of variance rate four given $\mathcal F_t$. To verify this, take bounded continuous functions of the curve prefix and finitely many prefix integrals up to rational times at most $t$. The lattice counterparts using the stopped polygons and partial values of §2 are measurable at $j(t)$ and converge jointly to those functions. For the continuation restart the comparison in driver.md in the chart on the left of (N4). Its inverse derivative at $\mathrm i$ in mesh units tends to infinity in probability by (N4), so the conditional law of the future driver increments on any fixed finite interval converges to the Brownian law. Hydrodynamic composition subtracts exactly the present driver and clock origin. The shift $t_j-t$ is negligible by tightness and continuity of the driver limit. Multiplying by the past tests and taking limits gives the asserted independence, by a monotone class argument. This step uses a fresh conditional comparison, with no adaptedness assumption on the auxiliary coupling for the initial domain.

## 4. Conditional first moments through the limit

Fix $f\ge0$ continuous of compact support in $D$. Write $A_t$ for the limiting marked integral of $f$ up to $t$, and put $D_t=D\setminus\Gamma(0,t]$, with the marks specified by (N4). We claim at rational $t$ that
$$
     E[A_\infty-A_t\mid\mathcal F_t]
                 =\frac{2 c_X}{\sqrt3}\int_{D_t} f(z)W_{D_t}^{\,c}(z)\,dA(z).
                                                                    \tag{N5}
$$
Here $dA(z)$ denotes planar area.

First cut off sites close to the stopped trace. In detail let $\chi$ be continuous increasing from zero on $[0,1]$ to one on $[2,\infty)$. Multiply $f(z)$ by $\chi(\operatorname{dist}(F^\delta(z),\gamma^\delta[0,u_j])/\epsilon)$ with the half-plane metric in SS Theorem 3.3, where $\gamma^\delta$ denotes the actual mapped curve. This cutoff is measurable at $j=j(t)$. In the joint representation it converges uniformly on the fixed support. The cutoff future mass converges to the corresponding marked mass after $t$, also in first moment by §2.

Its discrete conditional expectation is the sum over live sites of the cutoff weight times $\delta^{3/2}$ times the conditional mean in (N1). On a convergent representation, the nonzero terms eventually lie in a compact subset of $D_t$, since their distance in the initial chart from the limiting past is at least $\epsilon/2$. All such sites are then live. On this compact set the conformal radii in physical units converge uniformly and stay bounded below. By (H4) and (N4) the sine of the discrete angle converges uniformly to the continuum sine. Thus the conditional expectation converges to the integral on the right of (N5) with the limiting cutoff. This uses the Riemann sum with area $\sqrt3\,\delta^2/2$ per lattice site, and $S^{-1/2}=\delta^{1/2}\operatorname{crad}^{-1/2}$ for radius in physical units. Uniform integrability follows by conditional Jensen from §2. Testing the conditional expectation identity against the same bounded past tests as in §3 and passing to the limit proves the cutoff version of (N5).

Now let $\epsilon$ decrease to zero. The limiting future measure gives zero mass to the past trace by simplicity, graph support and the absence of an atom at $t$. Monotone convergence on both sides proves (N5). In particular there is no need to approximate the Green density uniformly up to the moving slit.

## 5. Identification

Let $A^*_t=\int_{(0,t]}f(\Gamma(s))\,d\Theta(s)$. By LR Theorem 1.1 and the joint filtration property in §3 above,
$$
           E[A^*_\infty-A^*_t\mid\mathcal F_t]
                         =\int_{D_t} f(z)G_{D_t}(z)\,dA(z).
$$
Indeed LR gives the identity in the half-plane for bounded piecewise smooth sets. Extend to compactly supported continuous tests by integration and approximation, and use the conformal factor from §1 and change of area. Conditioning on the extra past does not change the answer since the future SLE is obtained from the present maps and the independent driver increments. LR's deterministic normalization of capacity can equivalently be rescaled to ours.

Consequently $A_t-k_X A^*_t$ is a martingale on rational times by (N5), starting at zero. It has continuous paths of finite variation. On every bounded time interval it is bounded in absolute value by the integrable $A_\infty+k_X A^*_\infty$. Thus it is identically zero by uniqueness of the continuous finite-variation martingale, extending from rational times by continuity and uniform integrability. This proves (N2) on a countable determining family of tests. Every joint subsequential limit has the same identification, which completes the proof.
