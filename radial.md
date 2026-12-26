# Forgetting the incoming polygon in a weighted descent

Fix a site $z$ and $\epsilon\in(0,1/2)$. Start in either of two [marked polygons](setting.md), with
$$
          R\le S_i\le 2R,\qquad
          \epsilon\le h_i=h_{D_i}(z)\le1-\epsilon .
$$
Let $N=R^{1-\delta}$ for any fixed sufficiently small $\delta>0$. In each experiment run to $T_N$ with law tilted by $W_N/E W_N$ as in [(H7)](stages.md). Write $\phi_i^*$ for the terminal disk chart centered at $z$ with positive derivative, and $(A_i^*,B_i^*)$ for the terminal tip and target images in that chart. The two tilted histories can be coupled so that with probability at least $c_\epsilon>0$,
$$
 \begin{gathered}
     1/5\le h_i^*\le4/5 \quad(i=1,2),\\
     |A_1^*-A_2^*|+|B_1^*-B_2^*|+
        \frac1N\sup_{|w|\le 1-N^{-a}}
            |(\phi_1^*)^{-1}(w)-(\phi_2^*)^{-1}(w)|\le N^{-e}.     \tag{R1}
 \end{gathered}
$$
This holds for $0<e\le\delta/4$ and $0<a\le e/10$, when $R$ is large enough depending on the parameters. The lower bound does not decrease with $R$.

## 1. Comparison with a Brownian path in angle coordinates

We first work without the tilt in a single polygon. At a live time let $\alpha,\beta$ be angles for the tip and target in the centered disk with positive derivative, so the black interval runs counterclockwise from $\alpha$ to $\beta$. Use
$$
          H=\pi h,\qquad \widehat H=(\beta-\alpha)/2\in(0,\pi).
$$
Thus $|\widehat H-H|\le C S^{-c}$ by (H4). Put $T=\log(S_0/N)\le\delta\log R+\log2$, with $S_0$ the starting conformal radius. In this section we use running time $s=\log(S_0/S)$, terminating on reaching $T$. Stop also upon $\min(H,\pi-H)\le d$ for $d=R^{-\theta}$. We check both stops at each triangle. A step crossing the angular cutoff cannot freeze the site, by (H1) and (H4) with $\theta$ sufficiently small.

Use [stages §1](stages.md) with short step size $\ell=R^{-\chi}$, first choosing $\chi$ small enough using $N\ge R^{1/2}$, then $\theta$ sufficiently small. In this argument $P=C d^{-C}$ again denotes polynomial losses, with fixed exponents independent of the choices of these small powers. We can make all such losses at most $\ell^{-1/100}$ by decreasing $\theta$. Write $\tau_j$ for radial durations and $Y_j$ for increments of $H$ between short-step ends. By (H8)–(H11), including the possible last truncated step,
$$
 \begin{aligned}
    &|Y_j|\le C\ell,\quad 0\le\tau_j\le C\ell^2,\quad
      E_{j-1} Y_j=0,\quad E_{j-1}(Y_j^2-\tau_j)=O(P\ell^3),\\
    &\beta_j-\beta_{j-1}=\tau_j\cot H_{j-1}+O(P\ell^3).          \tag{R2}
 \end{aligned}
$$
Subscripts zero denote initial values. For the passive-motion formula, take the half-plane chart with center $\mathrm i$ and tip zero. Then $v=\tan\widehat H$, using infinity at $\widehat H=\pi/2$. In time $t$ the center moves to $\mathrm i(1-2t)+O(\ell^3)$ with derivative $1+2t+O(\ell^3)$. Restore it to $\mathrm i$ with positive derivative in the original centered coordinates. The passive angle $2\arctan v$, read modulo $2\pi$, changes by $4t/v+O(P\ell^3)$ since the new real coordinate is $(v+2t/v+O(P\ell^3))/(1-2t)+O(\ell^3)$ up to a circle rotation of $O(\ell^3)$. This calculation extends to $v=\infty$ by using the reciprocal coordinate. Use (H8) and replace $\widehat H$ by $H$. The same formulas hold through any prefix of a short step, dropping its lower time estimate.

On one Brownian path $B$ put
$$
     X_s=H_0+B_s,\qquad b_s=\beta_0+\int_0^s\cot X_u\,du,
                         \qquad a_s=b_s-2X_s,                    \tag{R3}
$$
where $\beta_0$ denotes the initial passive angle. The process is killed at the ends of $(0,\pi)$.

Here are details of the coupling. Embed the centered $Y_j$ successively as first Brownian exits from mixtures of intervals in $[-C\ell,C\ell]$, with the rest of each short step drawn conditionally as in [driver §2](driver.md). The embedding times $\sigma_j$ have conditional means $E_{j-1}Y_j^2$ and second moments at most $C\ell^4$. Stop also at $M=\lceil\ell^{-2-1/8}\rceil$ steps. The martingale maximal inequality and (R2) give, through all prefixes except on probability $O(\ell^{1/2})$,
$$
       \left|\sum(\sigma_j-\tau_j)\right|\le \ell^{1/2},\qquad
       \left|\sum(\tau_j-E_{j-1}\tau_j)\right|\le\ell^{1/2}.
$$
Indeed the mean errors cost $O(P M\ell^3)$ and the squared centered bounds are $O(M\ell^4)$. To rule out exhausting $M$, also bound the sum of actual interruption indicators minus their conditional probabilities in absolute value by $M/4$. The failure probability is $O(1/M)$ by the same inequality. At most one step is actually interrupted. Thus if $M$ is reached, (H11) implies total radial duration at least $c M\ell^2$, contradicting $T+O(\ell^2)$. Use Brownian oscillation at most $\ell^{1/8}$ on all intervals of length $3\ell^{1/2}$ up to $T+2$, with failure smaller than any power of $\ell$ by the reflection principle.

Consequently up to the earlier discrete stop the path $X$ stays at distance at least $d/2$ from the killing endpoints on these good estimates, including throughout every covered time interval. Indeed $H$ agrees with the embedded path at the short-step endpoints, and each step moves by at most $C\ell$ even through intermediate positions. Write $s_j=\sum_{k\le j}\tau_k$. At every step start, throughout $s_j\le s\le s_{j+1}$,
$$
   |X_s-H_j|\le C\ell^{1/8},\qquad
   |b_s-\beta_j|+|a_s-\alpha_j|\le C P(1+\log R)\ell^{1/8}.      \tag{R4}
$$
Use consistent lifts, (R2), the Lipschitz bound on $\cot$ and (H4). The estimates apply at the last endpoint as well. If the discrete stop occurs early by angle, continue the Brownian path and the discrete process with their ordinary respective conditional laws, retaining the already embedded Brownian segment. The finite triangular exploration itself needs only fresh randomness after the discrete stop.

## 2. Passing to the tilted law

For the continuum law on $[0,T]$ use density
$$
         \mathcal D=e^{T/2}\sin X_T\,\mathbf1_{\{\text{alive at }T\}}/
                      \sin H_0 .
$$
This has mean one by the killed Brownian martingale, using $\tfrac12\sin''=-\tfrac12\sin$. It gives the Markov process with generator $\frac12\partial_{xx}+\cot x\,\partial_x$ on $(0,\pi)$, together with the passive integral (R3). At a time below $T$ its restriction has the same density with that earlier time in place of $T$, also at bounded stopping times.

Take the original joint measure of §1, with discrete continuation to $T_N$ if needed. The discrete tilted density is $\mathcal D_{\rm lat}=W_N/E W_N$. Both densities are at most $C_\epsilon R^{\delta/2}$ by (H5) and (H7). The earlier interruption from the discrete angle cutoff has tilted mass at most $C_\epsilon R^{\delta/2}d$ under the discrete density, by the conditional estimate (H7) at the interruption and its weight bound $C d/\sqrt N$. If this cutoff is crossed simultaneously with the terminal radius the same bound holds. Under the continuum density, on good comparisons the corresponding event implies $X$ reached distance at most $2d$ from a killing endpoint by time $T$, using the Brownian modulus also for the last overshoot. Its tilted mass is at most $C_\epsilon R^{\delta/2}d$ by stopping the density there. On the other good comparisons, terminal time differs from $T$ by at most $C\ell^2$ and (H7), (R4) give
$$
          |\mathcal D-\mathcal D_{\rm lat}|
                  \le C_\epsilon R^{\delta/2}
                        \big(\ell^{1/8}+N^{-c}\big).
$$
Choose $\delta>0$ sufficiently small relative to $\theta,\chi$ and all fixed exponents of the mesh errors. The coupling restricted by the smaller of the two densities on the good comparisons reaching the terminal radius without angular interruption is a common sublaw of mass at least $1-C_\epsilon R^{-c_1}$ for fixed $c_1>0$. Complete its two marginal deficits arbitrarily. This proves a coupling of the tilted laws keeping (R4) except on a power-small event. In particular it uses no change of drift inside the lattice approximation argument.

## 3. Uniform control of inverse maps

At each short step let $\psi_j$ be the inverse of the transition map in the centered disk, taking that disk at step $j$ back into the previous centered disk with zero fixed and derivative $e^{-\tau_j}>0$. Its image is contained in the disk. Uniformly for $|w|\le1-\eta$, $\eta=N^{-a}$ with $a$ sufficiently small, the expansion is
$$
     \psi_j(w)=w-\tau_j V(w,\alpha_{j-1})+O(C\eta^{-C}\ell^3),
                 \quad V(w,\alpha)=w\frac{e^{i\alpha}+w}{e^{i\alpha}-w}.
                                                                    \tag{R5}
$$
Indeed in the centered half-plane coordinates of §1 the map before recentring is $v\mapsto v+2t/v+O(\ell^3/|v|^2)$ away from the hull by the elementary Herglotz estimate of stages §1. After recentring, multiply by $1+2t+O(\ell^3)$, translate by $O(\ell^3)$ and allow a rotation of $O(\ell^3)$ in disk coordinates. Substitution in the Cayley map gives the forward expansion with $+\tau_j V$. On the specified compact set and a neighborhood with half its margin, the coordinate changes and their first two derivatives cost at most powers of $\eta^{-1}$. Invert the expansion there, using $C\eta^{-C}\ell^2\ll\eta$ and the fact the inverse fixes zero and obeys Schwarz's lemma.

For the Brownian angles use the corresponding backward radial flow, on reversing any time interval $[t_1,t_2]$ solving
$$
             \dot w_v=-V(w_v,a_{t_2-v}),\qquad 0\le v\le t_2-t_1.
$$
This defines a univalent self-map fixing zero with derivative $e^{-(t_2-t_1)}$. Indeed the radial modulus cannot increase by the sign of the real part of $(e^{i\alpha}+w)/(e^{i\alpha}-w)$, and existence, injectivity and the derivative follow from the differential equation. Denote the map from $T$ back to zero by $\Psi$. On each interval of (R4), integrating this equation gives (R5) for its corresponding map with the additional error
$$
              C\eta^{-C}\tau_j\big(C P(1+\log R)\ell^{1/8}
                                                   +\ell^2\big).
$$
For the final step truncate the last Brownian interval to end at $T$, costing at most $C\eta^{-C}\ell^2$ additionally. The last discrete interval may be a partial short step.

All maps under composition continue to take $|w|\le1-\eta$ into itself. Telescope their differences, using Schwarz–Pick for the outside maps or their derivative bound $C/\eta$ on this compact disk. Thus with $I=\psi_1\circ\cdots\circ\psi_m$ through the final discrete step,
$$
          \sup_{|w|\le1-\eta}|I(w)-\Psi(w)|
               \le C\eta^{-C}\big(M\ell^3+\ell^2
                                    +P(1+\log R)^2\ell^{1/8}\big).
$$
Let $f$ be the initial inverse chart, $f(0)=z$, $f'(0)=S_0>0$. By distortion its derivative here is bounded by $C S_0\eta^{-3}$. Thus the difference of $f\circ I$ and $f\circ\Psi$ divided by $N$ is at most $R^{-c_2}$ with $c_2>\delta$ for all sufficiently small $\delta$, $a\le\delta/40$. This follows by the same order of choices as in §2. The tilted coupling compares the actual normalized inverse map to this continuum construction, with the angular error bounded in (R4).

## 4. Synchronizing two continuum paths

Set $K=\log(R/N)-1$. For large $R$ this exceeds one. In experiment $i$ reserve the last $K$ units of radial time. The preceding duration $t_i=T_i-K=1+\log(S_i/R)$ belongs to $[1,2]$. At this time the joint law of $(X,b\bmod 2\pi)$ in (R3) under the tilted law dominates a constant $c_\epsilon>0$ times common uniform probability on
$$
                      [\pi/3,2\pi/3]\times\mathbb S^1 .
$$

Here is a direct proof. First use the ordinary Brownian path and condition on an endpoint $x$ in this interval, where the endpoint density has a fixed positive lower bound. Parameterize the path on the unit time interval. Also condition on its values at $1/4$ and $3/4$, writing them as $u-v,u+v$. The conditional joint density of these two coordinates is bounded below for $0\le u\le\pi$, $|v|\le1$, uniformly in the initial angle and $t_i$. The centered residual bridges on the three subintervals are independent of these coordinates. For a small number $\eta_0>0$ depending on $\epsilon$, restrict to $|v|\le\eta_0/4$ and bridges of sup norm at most $\eta_0/4$. This costs a fixed positive factor in the density comparison. Vary $u$ from $2\eta_0$ to $\pi-2\eta_0$. All paths stay in $[\eta_0,\pi-\eta_0]$ when $\eta_0$ is small enough. The integral of $\cot X$ over the whole time decreases strictly in $u$, since the piecewise linear coefficient is one in the middle half and nonnegative elsewhere. Its derivative has magnitude bounded above by $C\eta_0^{-2}$. The range includes $[-4\pi,4\pi]$ for sufficiently small $\eta_0$. At the first end the middle half contributes at least $c/\eta_0$, while any negative contributions from the other portions are bounded in terms of $\epsilon$. The reversed bound holds at the other end. This gives the required lower bound on the density modulo $2\pi$, irrespective of the initial passive angle. The tilt at the endpoint $x$ is bounded below by a positive constant. This proves the common-component claim.

Couple the two states to coincide on that component. Thereafter use exactly the same tilted path and passive evolution through the final $K$ units. The chance of ending in $[\pi/3,2\pi/3]$ is bounded below. Indeed the tilted transition density at time $K$ is
$$
   \frac{2\sin y}{\pi\sin x}
             \sum_{j\ge1}e^{-(j^2-1)K/2}\sin(jx)\sin(jy).
$$
For $x,y$ in the indicated interval the first term dominates for large $K$, as required. The expansion is the ordinary Dirichlet heat kernel on $(0,\pi)$ multiplied by the tilt.

On this event the final continuum angles agree and the map $J$ from the common last portion has $J'(0)=e^{-K}$ and $J(0)=0$. Koebe growth gives $|J(w)|\le e^{-K}\eta^{-2}$ on the tested disk. The two maps from the synchronized state back to the respective physical domains, say $P_i$, are univalent on the disk, with $P_i(0)=z$ and
$$
                          P_i'(0)=S_i e^{-t_i}=N e^K .
$$
Their linear terms cancel exactly. Taylor's estimate from Koebe growth therefore gives
$$
                 |P_1(J(w))-P_2(J(w))|/N\le C e^{-K}\eta^{-4}.
$$
This bound is $o(N^{-e})$ in the stated range.

Finally sample the lattice histories given the respective continuum paths from §2. Each marginal coupling still has failure probability $O_\epsilon(R^{-c_1})$. Subtract those failures from the positive common probability. Sections 1 and 3 give the two remaining angular and map comparisons, and (H4) gives the terminal harmonic measure bounds. This proves (R1).
