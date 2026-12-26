# A near-boundary corridor in the initial half-plane

Use [the chordal chart and interpolation](driver.md). The maps are hydrodynamically normalized, $\partial_t g_t=2/(g_t-U_t)$. We allow the jumps of the driver between crosscuts and the separate values of $U_j$ at triangle times.

Start at time zero or condition on a stopped triangle history at time $\sigma$ whose entire hull is in $|w|\le r/10$. Work in the **original** half-plane coordinates until capacity time one, including the first triangle endpoint at or after this time. Let $0<\delta\le r/100$ and $0<r\le1\le R$. Suppose a fresh coupling from this history gives the following, with conditional failure probability at most $\xi$.

* On the continuation the driver is within $\varepsilon\le\delta$ of $U_\sigma+2B_{t-\sigma}$ for a conditionally standard Brownian motion. Include the values at triangle times as well as the slit interpolation.
* At every triangle step the new triangle in the chart just before this step lies within $\mu\le\delta$ of the current driver. The coupled duration is bounded by two and covers the terminal triangle.

These hypotheses follow from [driver §§1–2](driver.md) with a power buffer. For the fresh comparison use the current chart $g_\sigma F-U_\sigma$ at the stopping time, and, for example, request the estimate through two units of additional time. No conditioning on success of an earlier Brownian coupling is needed.

Then the conditional probability of a visit by a remaining explored triangle to
$\{r\le |w|\le R,\ 0\le\operatorname{Im}w\le\delta\}$
is at most
$$
          \xi+C\,\frac{1+\log(1/r)}{\log(r/\delta)}.           \tag{C1}
$$
This includes visits of the actual explorer and bounds the requested error with $1+\log(R/r)$ in the numerator as well. If a separate rule cuts short the comparison, use only visits up to that stop. All constants are uniform in the indicated initial history.

## 1. Starting distances

Put $x_0=r/2$, $\rho=r/10$. In the initial case take $g_\sigma$ to be the identity and $U_\sigma=0$. Otherwise
$$
    |U_\sigma|\le2\rho,\qquad
    x_0\le g_\sigma(x_0)\le x_0+\rho^2/x_0,
$$
so $g_\sigma(x_0)-U_\sigma$ is comparable to $r$. The same bounds hold after reflection for the negative ray. For these half-disk comparisons map out the full radius-$\rho$ half-disk by $z\mapsto z+\rho^2/z$. This factors through $g_\sigma$ by mapping out the remaining hull. Each hydrodynamic mapping-out function moves exposed real points beyond the hull to the right on the right ray, and to the left on the left ray. This follows, for example, from the inverse-map Herglotz integral $w-\int (w-u)^{-1}\,d\vartheta(u)$ with positive measure supported on the mapped hull interval. Letting the real points approach $\pm\rho$ bounds that interval for $g_\sigma$ by $[-2\rho,2\rho]$. The current marked point maps into this interval.

In particular the physical inverse derivative at $\mathrm i$ for the current chart is comparable to the original $L=|(F^{-1})'(\mathrm i)|$. Indeed $g_\sigma^{-1}(\mathrm i+U_\sigma)$ stays in a fixed compact subset of $\mathbb H$ and this inverse derivative is bounded above and below by constants. This follows from the same integral, whose mass is the half-plane capacity, at most $\rho^2$ by the half-disk comparison and additivity. Now use distortion for $F^{-1}$.

## 2. First triangle and the vertical segment

Consider the first new **closed triangle** meeting the entire strip $x\ge x_0,\ 0\le y\le\delta$. Before this triangle the open part of the strip remains in the domain, since it is connected to infinity along the strip and all earlier triangles miss it. The same applies during their crosscut interpolations, which only draw pieces of those triangles before filling pockets. In particular the real ray to the right of $x_0$, including $x_0$, is accessible and uncut throughout the preceding steps.

Write $g_j,U_j$ at the time just **before** this first triangle, and let $x+\mathrm i y$ be any point of the intersection. Then
$$
              0<g_j(x_0)-U_j\le g_j(x)-U_j\le 8\delta+4\mu .   \tag{C2}
$$
The order comes from the untouched right ray. For $y=0$ the triangle diameter control around $U_j$ suffices. For $y>0$ take the image under $g_j$ of the vertical segment from $x$ to $x+\mathrm i y$, and join its upper endpoint to $U_j$ by a straight segment of length at most $\mu$. This union contains a crosscut from $g_j(x)$ to $U_j$. Indeed follow the mapped segment from the real line to its first intersection with the short segment and continue along that short segment.

Brownian motion from $g_j(\mathrm iY)$ for sufficiently large $Y$ can exit the half-plane through the real interval between the endpoints only after meeting this crosscut. The chance of meeting its first part is at most that of hitting the original vertical segment from $\mathrm iY$ before exiting the full half-plane, by conformal invariance. From any point of that vertical segment, the probability of exiting in $[x-2\delta,x+2\delta]$ is at least $1/2$ by the Poisson formula. Hence the first cost is at most $8\delta/(\pi Y)$. The short segment lies in the half-disk of radius $\mu$ at $U_j$, whose hitting probability is asymptotic to $4\mu/(\pi Y)$ by its mapping-out function. Multiply the interval exit probability by $\pi Y$ and send $Y\to\infty$, using $g_j(\mathrm iY)=\mathrm iY+O(1/Y)$. This calculation is deterministic for each given step.

## 3. Driver comparison and the logarithmic cost

Let $G_t$ solve the real Loewner equation from $G_\sigma=g_\sigma(x_0)$ with driver $V_t=U_\sigma+2B_{t-\sigma}$. The distance $X_t=G_t-V_t$ solves
$$
                   dX_t=-2\,dB_{t-\sigma}+2\,dt/X_t .
$$
Thus conditional on the history it has the law of twice the radius of a planar Brownian motion started at radius $X_\sigma/2$, by Itô's formula and uniqueness away from zero. It stays positive almost surely.

On the coupling event $|G_t-g_t(x_0)|\le\varepsilon$ up to the pre-step time in (C2). Indeed when the difference exceeds $\varepsilon$ its derivative is nonpositive by the ordering of the positive denominators, and below $-\varepsilon$ the derivative is nonnegative. The real images are continuous and the differential comparison holds almost everywhere, so jumps between driver choices have no cost in this argument. Throughout each preceding interpolation the driving point is on the left of the untouched right ray. By (C2) a visit on the right forces $X_s\le14\delta$ for some $s\le\sigma+2$.

Let $\tau$ be the first time $X$ reaches $b=14\delta$. The stopped logarithm is a martingale over this bounded duration because its stochastic coefficient is bounded. Consequently with probabilities and expectations conditional on the initial history,
$$
   \Pr(\tau\le\sigma+2)\log(X_\sigma/b)
       =\mathbb E[\mathbf1_{\{\tau>\sigma+2\}}\log(X_{\sigma+2}/X_\sigma)]
       \le \log(1/r)+C.
$$
The positive part of $\log X_{\sigma+2}$ has uniformly bounded expectation by the planar representation. Since $X_\sigma\ge3r/10$ and $r/\delta\ge100$, the logarithm on the left is bounded below by a positive constant times $\log(r/\delta)$. The same argument applies after reflection for the left side. A visit in (C1) must occur on one of these two sides, proving (C1).

For $r=L^{-\gamma}$, $R=L^\gamma$ and $\delta=L^{-\tau_0}$ with $0<\gamma<\tau_0$, the extra error beyond $\xi$ has upper limit at most $C\gamma/(\tau_0-\gamma)$. This can be made arbitrarily small at fixed $\tau_0$ by choosing $\gamma$ small.

## 4. A power aperture at positive probability

There is a different useful form with **no ordering of the two exponents**. Take $r=L^{-\gamma}$, $\eta=L^{-\tau}$, with $\gamma,\tau>0$ fixed. Require the coupling failure probability to be $o(1)$ and the two errors $\varepsilon,\mu=o(r\sqrt\eta)$. This requires a power buffer against [the mesh and coupling exponents](driver.md), for example $\gamma+\tau/2<c$ when both errors are $O(L^{-c})$. For every fixed time horizon $T>0$ and driver cap $b>0$, condition as above at time $\sigma$. With conditional probability at least $p=p(\gamma,\tau,T,b)>0$, for all sufficiently large $L$, all the following hold through the first triangle endpoint at or after $T$.

* On the continuation, $|U_t|\le b$ and
$$
     \pm(g_t(\pm r/2)-U_t)\ge\eta(r+\sqrt t) .                 \tag{C3}
$$
  This includes the interpolation and all endpoint values.
* No explored triangle meets
$$
           \{|w|\ge r,\quad 0\le\operatorname{Im}w\le\eta |w|\}.
                                                                     \tag{C4}
$$
  In particular the entire filled hull misses the open part of this region, which remains connected to infinity. The same applies to the actual trace.

Use the fresh coupling for an extra $T+1$ units of time. We give details, since the two distances in (C3) use the same noise. Put $s=t-\sigma$, $u=\sqrt\eta$, and consider the two Brownian real-image gaps $X_s^\pm$ as in §3, from $\pm r/2$ with the respective signs. Each separately has the Bessel law used there. We claim that with a fixed positive probability both satisfy
$$
          X_s^\pm\ge 4u(r+\sqrt s),\qquad 0\le s\le T+1 ,
                                                                     \tag{C5}
$$
jointly with $\sup_{s\le T+1}|2B_s|\le b/2$.

Choose an integer $m$ with $q=\gamma/m<\tau/100$, and a small fixed $a\in(0,\min(1,T))$, specified below. Use the times
$$
             s_j=r^2(a/r^2)^{j/m},\qquad j=0,\ldots,m .
$$
Start block 1 at **zero** and end it at $s_1$. Subsequent blocks are $[s_{j-1},s_j]$. At the start of each block require both distances at least $d\sqrt{s_{j-1}}$, for a small constant $0<d<1/10$, initially guaranteed by §1. At the end require both distances at least $d\sqrt{s_j}$. Conditional on the start, the chance of failing either one of these two end tests is at most $C d^2$ in total, by the planar Gaussian density at elapsed time at least $s_j/2$.

Within the block, for each sign, use the lower threshold $8u\sqrt{s_j}$. For its hitting probability the worst allowed starting value is $d\sqrt{s_{j-1}}$, by pathwise comparison for the Bessel equation with the same noise. The logarithm estimate of §3, rescaled by $\sqrt{s_j}$, bounds this probability by
$$
    \frac{\log(\sqrt{s_j/s_{j-1}}/d)+C}
         {\log(d\sqrt{s_{j-1}/s_j}/(8u))}
                \ \longrightarrow\ \frac{q}{\tau/2-q}<\frac1{16}.
$$
Choose $d$ small enough. A union bound gives conditional chance at least $1/2$ of passing the whole block, including its endpoint, for all large $L$. This proves (C5) up through $a$ with probability at least $2^{-m}$, with terminal gaps at least $d\sqrt a$. The choice of $a$ can ensure $\Pr(\sup_{s\le a}|2B_s|>b/4)<2^{-m-1}$. On the remaining time require the independent Brownian increment process, multiplied by two, to stay within $\min(b/4,d\sqrt a/2)$ of zero. This has positive probability. Each gap then stays above $d\sqrt a/2$ by its positive drift, proving the claim. No independence of the two signs is used.

Additionally, with failure probability $o(1)$ the Brownian path satisfies
$$
                  |2B_s|\le \eta^{-1/4}(r+\sqrt s)
                        \qquad(0\le s\le T+1).
$$
Use the Gaussian maximum bound first up to $r^2$, then on dyadically growing intervals, $O(1+\log L)$ in number. Intersect with the coupling event, keeping a fixed positive probability. The resulting driver obeys $|U_t|\le b$ and $|U_t|\le 2\eta^{-1/4}(r+\sqrt s)$ by §1. The elapsed time and total time are interchangeable up to constants in these envelopes, since $\sigma\le r^2/200$.

For the right side, consider the first closed triangle meeting $x\ge r/2,\ 0\le y\le 2\eta x$. Prior to that step this connected region is untouched, just as in §2. Hence the ODE comparison gives a right gap at least $3u(r+\sqrt s)$ up to the pre-step time. At any intersection point (C2) with local vertical bound $2\eta x$ gives
$$
             g_j(x)-U_j\le16\eta x+4\mu.
$$
Since $g_j(x)\ge x$, this implies $x\le C\eta^{-1/4}(r+\sqrt s)$. Consequently the right gap is $O(\eta^{3/4}(r+\sqrt s)+\mu)=o(u(r+\sqrt s))$, a contradiction. Reflect for the left side. These two regions cover (C4) for large $L$, and the comparison now holds for the entire duration, giving (C3).
