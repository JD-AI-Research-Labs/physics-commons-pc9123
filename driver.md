# Quantitative chordal comparison in the current polygon

Use [the triangular exploration](setting.md) with $F:D\to\mathbb H$ taking the tip to zero and the other mark to infinity. Set
$$
      L=|(F^{-1})'(\mathrm i)| .
$$
No regularity or bounded aspect ratio is required. At each triangle endpoint use the map $g_j$ from the image of the remaining polygon in this initial chart onto $\mathbb H$ with normalization $w+2t_j/w+O(w^{-2})$. That is, $t_j$ is half the usual half-plane capacity. The position $U_j$ is the image of the new tip under $g_j F$. Initially $g_0$ is the identity and $U_0=0$.

For any fixed $T>0$ we can couple this process to a standard Brownian motion $B$ with the following conclusions, except with probability $O_T(L^{-c})$ for some absolute $c>0$. We assume $L$ large enough depending on $T$.

1. The process reaches a first step $j_*$ at or after time $T$, with the target still present. Every elementary time increment through $j_*$ is at most $C_T L^{-c}$. In the chart just before an elementary step its whole hull including swallowed pockets has diameter at most $C_T L^{-c}$. In the **initial** chart the full hull to time $t_{j_*}$ is contained in the disk about zero of radius $C(1+\sqrt T+\sup_{s\le T+1}|B_s|)$. Every explored triangle up to this time has diameter at most $C_T L^{-c}$ in the initial chart.
2. There is a piecewise Loewner interpolation with these exact maps, and associated drivers $U(s)$, such that
$$
       \sup_{0\le s\le t_{j_*}} |U(s)-2B_s|\le C_T L^{-c}.      \tag{D1}
$$
This includes all $U_j$ at their times. It holds also for the piecewise constant interpolation of the positions. The interpolating hulls in this statement serve only to describe maps, since the path in each physical triangle is already specified by SS.
3. For $s\le t_{j_*}$ write
$$
      G_s^U(w)=(g_s^U)^{-1}(U(s)+w),\qquad
      G_s^B(w)=(g_s^{2B})^{-1}(2B_s+w),
$$
with $g^U$ the interpolated maps. Then for $y=\operatorname{Im}w\in(0,1]$,
$$
        |G_s^U(w)-G_s^B(w)|+y\,|(G_s^U)'(w)-(G_s^B)'(w)|
                                      \le C_T L^{-c}/y.           \tag{D2}
$$
At $s=t_{j_*}$ the Brownian expression on the right of the comparison can instead be evaluated at time $T$, with a possible decrease of $c$. In particular on $\operatorname{Im}w\ge\lambda^{1+a}$, $|w|\le\lambda^{1-a}$, $\lambda=L^{-\gamma}$, $0<a\le 1/8$, the absolute errors of both map and derivative are $O_T(L^{-c/2})$ for $\gamma$ sufficiently small. The bounds hold simultaneously, including at $\mathrm i\lambda$.

## 1. Controlling the mesh

We give details to ensure uniformity at rough and moving walls. In the disk chart centered at $F^{-1}(\mathrm i)$ **every** elementary triangle in the closed initial domain has image diameter at most $C L^{-\alpha}$ for some $\alpha>0$. The initial conformal radius is $2L$. At distance at least $\sqrt L$ from the wall the bound follows from the interior derivative estimate. Otherwise use the angle estimate in [setting §3](setting.md) for the triangle joined to a nearest boundary point by a segment. Thus in the initial upper half-plane chart every triangle meeting $|w|\le M$ has diameter at most $C(1+M)^2L^{-\alpha}$, provided $(1+M)L^{-\alpha}$ is small, by the Cayley map. This holds for triangles at the first and last times of any interval considered here.

Use temporarily the cutoff $|U_j|\le L^\zeta$, with a sufficiently small fixed $\zeta>0$. For a probe take $\mathrm i H$ where $H=10\sqrt{T+2}$. Its image under the evolving maps through time $T+1$ has imaginary part between $H/2$ and $H$ and real part bounded by $C_T$. Indeed for the chordal equation $\partial_s g_s=2/(g_s-U)$ the derivative of the squared imaginary part is at least $-4$, and the speed is at most $2/\operatorname{Im} g_s$. The derivative at the probe and its reciprocal are bounded by $C_T$ by differentiating the equation. For a polygon at one of these times the inverse map $(g_j F)^{-1}$ consequently has derivative comparable to $L$ there by initial distortion. Throughout the disks of radius $1/4$ at $U_j+\mathrm i$ and $U_j+1+\mathrm i$ its derivative is at least $c_T L(1+L^\zeta)^{-C}$ by half-plane distortion. In particular at those points the physical conformal radii are at least $L^{1/2}$ for large $L$. The same estimate works for any horizontal offsets bounded by two.

Here is the inductive construction justifying the estimates. In the current chart the triangle at the active end is in a half-disk about $U_j$ of radius
$$
                         \mu=C_T L^{-\alpha_1}
$$
for some $\alpha_1>0$, by the wall estimate centered at $U_j+\mathrm i$. In particular it misses the target. Its hull fills only pockets in this half-disk, as the region exterior to the half-disk is connected to infinity. The new polygon is obtained by replacing part of the old wall by the sides of the triangle facing the retained component. These sides form a simple crosscut in the old domain. Indeed if the third vertex was new there are two sides, and if it was old use the single side facing the retained component. Draw its image starting from one end and parametrized by half-plane time. Up to the last endpoint it is a simple slit, and at its final time it has the required hull by kernel convergence at closure. Equivalently, every compact path on the retained side stays available, every interior point of the crosscut is eventually reached or approached, and the final endpoints lie on the old wall. The simple slit equation is [SS §2](https://arxiv.org/pdf/math/0310210#page=3). Throughout this interpolation the capacity is bounded by $C\mu^2$ and the driving positions are within $C\mu$ of $U_j$, by the same half-disk estimates used in [(H8)](stages.md). At the final time take the actual mapped tip $U_{j+1}$, also in this interval. A jump between two choices at an endpoint is immaterial for the differential equation. This extends the probe controls to the next time by induction. In the estimates below we stop only after a short step, so allow $2 L^\zeta$ as a temporary cutoff for the running positions.

## 2. Coupling in blocks of small capacity

Take $\ell=L^{-\beta}$ with fixed $\beta>0$ sufficiently small. Use $\mu\ll\ell^4$ and require all the harmonic measure errors below at physical scale at least $L^{1/2}$ to be $O(\ell^4)$. From a triangle endpoint start a short step and end it at the first triangle endpoint with elapsed time $t\ge\ell^2$ or driver displacement $|X|\ge\ell$ relative to the start. Only begin steps at total times below $T$ and positions of modulus below $L^\zeta$. Take complete short steps, including the last one. They end since the finite exploration cannot terminate within these cutoffs by §1.

Conditionally on the history at each short-step start,
$$
 \begin{gathered}
     |X|\le2\ell,\quad 0\le t\le2\ell^2,\quad X^2+t\ge\ell^2,\\
     EX=O(\ell^3),\qquad EX^2=4Et+O(\ell^3),\qquad Et\ge c\ell^2 .   \tag{D3}
 \end{gathered}
$$
Indeed work in current coordinates translated by the starting driver, with no change of scale. Use the proof of (H8)–(H9) in [stages §1](stages.md) with the passive point at infinity. The two fixed probes $\mathrm i,1+\mathrm i$ in these translated coordinates have inverse images at the stated large physical scales. At their nearest lattice sites the harmonic measures are martingales. The probes remain within the protected region throughout this small step since the added hull is contained in $|w|\le C\ell$ here. For this last bound, points farther away move at most $C\ell^2/|w|$ up to the stop under the equation in §1. The expansion at the probes is $g(w)=w+2t/w+O(\ell^3)$. The transport term involving $1/v$ in (H9) disappears. The two conditional moment conclusions follow, giving the last bound by the lower bound on $X^2+t$.

For clarity we include the coupling calculation. Stop also after $M=\lceil\ell^{-2-1/8}\rceil$ short steps. In a Brownian path embed the centered increments $Y=(X-EX)/2$ in succession. A centered law in $[-C\ell,C\ell]$ is a mixture of centered two-point laws on $\{-a,b\}$ and a possible atom at zero. With $\mu_-,\mu_+$ its negative and positive magnitude measures, the mixing weights are $(a+b)\mu_-(da)\mu_+(db)/m$, where $m$ is the common first moment of the two measures. Treat $m=0$ by the zero atom. For each draw use Brownian exit from $(-a,b)$ to realize the increment, with time zero at the atom, and sample the rest of the short step with its conditional law given this increment. By the strong Markov property one may iterate, completing the Brownian path with fresh increments as necessary. With conditional expectations given the past, the time $\sigma$ used in this embedding has
$$
                   E\sigma=EY^2=Et+O(\ell^3),\qquad E\sigma^2\le C\ell^4 .
$$
Use Brownian optional stopping and comparison with exit from the full enclosing interval. The construction preserves each actual exploration history law through the stopping rule.

Except on probability $O_T(\ell^{1/2})$, all prefixes satisfy
$$
      \left|\sum(\sigma-t)\right|\le \ell^{1/2},
        \qquad \left|\sum(t-Et)\right|\le\ell^{1/2}.
$$
Indeed the drift errors cost $O(M\ell^3)$ and the maximal centered sums obey the second moment bound $C M\ell^4$. Thus $M$ cannot be reached without crossing the time or position cutoff, by (D3). Except with failure smaller than any power of $\ell$, on $[0,T+2]$ the Brownian oscillation on all intervals of length at most $3\ell^{1/2}$ is at most $\ell^{1/8}$ and its maximum modulus is below $L^\zeta/4$. Use the reflection principle on overlapping subintervals. Consequently the position cutoff cannot be reached first. Indeed at short-step endpoints the accumulated driver differs from twice the Brownian value at the elapsed time by at most $2\ell^{1/8}+C M\ell^3$, and during each step all driver values are within $C\ell$ of its start. This proves (D1), including up to the first triangle endpoint past $T$. Only the coupling uses the remainder of the last short step. The polygon at that first endpoint is determined by the ordinary stopped exploration.

The global hull bound follows from the equation, since a point above height $2\sqrt s$ cannot yet be swallowed by time $s$, and points with real part beyond the driver's range stay outside that range. By the initial mesh estimate, decreasing $\zeta$ as necessary, all the explored triangles have power-small diameter in the initial chart. This last assertion concerns the triangles and hence the actual successive explorer segments. Pockets swallowed at an individual step have been controlled in the map just before that step.

## 3. Inverse maps

For any two drivers within $\epsilon$ uniformly through time $s\le T+1$, compare the centered inverse images of $w$ by running the chordal equations backwards. For driver $U$ write
$$
      Z_v=w+U(s)-U(s-v)-\int_0^v 2/Z_j\,dj,\qquad 0\le v\le s .
$$
The final point is $Z_s+U(0)$. This equation also holds with the jumps and endpoint choices of §1 by using the uncentered flow. With $Y_v=\operatorname{Im}Z_v$ we have $Y_0=y$, $\partial_v\log Y_v=2/|Z_v|^2$, and $Y_v^2\le y^2+4v$. For a second flow $\widetilde Z$ the difference is bounded by $2\epsilon$ plus the integral of the difference against $2/(|Z_v||\widetilde Z_v|)$. The integral of this coefficient is bounded by
$$
    \int_0^s \big(|Z_v|^{-2}+|\widetilde Z_v|^{-2}\big)\,dv
       =\tfrac12\log(Y_s\widetilde Y_s/y^2)\le\log(C_T/y)
$$
for $0<y\le2$. Thus Gronwall costs at most $C_T/y$. Cauchy's estimate on the disk of radius $y/2$ gives the derivative comparison.

For the comparison at $t_{j_*}$ with Brownian time $T$, run the two reverse equations for their common duration $T$. The driver inputs differ by at most a power error by (D1), the elementary time bound and the Brownian modulus in §2. During the leftover time of length at most $C\mu^2$ the uncentered flow moves by at most $C\mu^2/y$. The same Cauchy estimate applies. This proves (D2) and the rectangle assertion.
