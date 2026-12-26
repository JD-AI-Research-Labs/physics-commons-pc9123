# A Green weight with summable relative errors

Use [the notation and estimates for a marked site](setting.md). Denote its initial conformal radius by $S_0$. Write
$$
      W(D,z)=S^{-1/2}\sin(\pi h_D(z)),\qquad S=S(D,z),             \tag{H6}
$$
using the **discrete** harmonic measure. Give a frozen state weight zero. For $r\le S_0$ stop at the first live state of conformal radius at most $r$ or at freezing, whichever comes first. Write $T_r$ for this stop, and $W_r$ for its value of (H6). We prove that, uniformly over starting polygons and marks,
$$
                     E W_r=W_0(1+O(r^{-c}))                      \tag{H7}
$$
for $r$ above an absolute constant, where $W_0$ denotes the starting weight and $c>0$ is absolute. Here and below the notation $W_0$ always refers to the initial state. The precision is relative even when one side has arbitrarily small harmonic measure. If the starting harmonic measure is zero or one, the martingale (H1) stays constant, so (H7) holds exactly.

## 1. Radial moments while both colors are visible

Fix a large scale $r$. Consider states with $r<S\le2r$ and stop on crossing below the scale, including equality, or on freezing. First we work through any part of such a stage starting with
$$
                  m=\min(h,1-h)\ \ge d^2,\qquad d=r^{-\theta}
$$
and interrupted as soon as $m<d^2$. The positive exponent $\theta$ will be small. We give the local calculation to keep the powers uniform. It is the two-probe method of [Schramm and Sheffield, §4](https://arxiv.org/pdf/math/0310210#page=8) in a chart adapted to the site.

At a short-step start map $z$ to $\mathrm i$ and the active end to $0$ in the upper half-plane. Write $v$ for the image of the other end, possibly infinity. Then $|v|\ge c d^2$ by (H4), since $\sin(\pi\omega_D(z;(a,b)))$ is half the distance of the marks on the centered circle. Use $P$ to denote an upper bound $C d^{-C}$ with fixed finite exponents allowed to increase.

Put $\ell=r^{-\beta}$ with $\beta>0$ sufficiently small for all preliminary mesh errors below to be $O(\ell^4)$, and choose $\theta>0$ sufficiently small after $\beta$ so $\ell\ll d^2$ and all polynomial losses in the proof of this section are at most $\ell^{-1/4}$. Close a short step when half-plane capacity first reaches $2\ell^2$ or the mapped active end has moved at least $\ell$, checking after each triangle. Use the hydrodynamic normalization on mapping out the hull, starting afresh in the stated initial chart for each short step. Also end it on either interruption of this part (radius, freezing or small angle).

Write $2t$ for the accumulated capacity and $X$ for the active end at this stop. The following estimates hold, with $g$ the mapping-out function, primes on marked data indicating new positions and $\tau=\log(S/S')$,
$$
 \begin{gathered}
   |X|\le2\ell,\quad t\le 2\ell^2,\quad
   X^2+t\ge \ell^2\ \text{unless interrupted},\\
   g(w)=w+2t/w+O(\ell^3),\quad v'=v+2t/v+O(P\ell^3),\\
   \tau=4t+O(\ell^3).                                             \tag{H8}
 \end{gathered}
$$
Here $w$ ranges in fixed small neighborhoods of $\mathrm i$ and $1+\mathrm i$, and infinity stays fixed. The site cannot freeze in such a step. Indeed, while the accumulated capacity is small and the active image near zero, each triangle is within $O(r^{-c})$ of the active end in the current chart by (H4). The center image is close to $\mathrm i$ and the passive end stays away from this neighborhood of the active end. The component containing the center therefore also abuts the passive end. This is the component retained by the exploration. A newly cut pocket is inside the same small half-disk. The triangle has no interior probe.

Here are details on the geometric estimates used in this argument. For a hull in a half-disk of radius $\lambda$ the capacity is at most $C\lambda^2$ and the image of the hull on the real axis lies within $C\lambda$ of its center, by the half-disk bound or the area theorem with Schwarz reflection. For an elementary hull centered at $x$ and capacity $2\,dt$ the map away from the hull is
$$
              w+2\,dt/(w-x)+O(\lambda\,dt/|w-x|^2)
                          \qquad (|w-x|\gg\lambda).
$$
This follows by inverting the Herglotz integral for the inverse map, with positive mass $2\,dt$ supported on the mapped interval. The new marked midpoint after this triangle is on the changed sides and moves by at most $C\lambda$. For the estimate at the start of each elementary step one takes $\lambda=O(r^{-c})$ in the current chart. The disk chart centered at the site transforms to it with bounded Lipschitz constant near this tip so long as the center is near $\mathrm i$ and the active end near zero. Summing the expansion up to the first stop gives (H8), including the derivative estimates at the probes by Cauchy's formula. Indeed displacements there are $O(\ell^2)$ and at $v$ they are $O(\ell^2/|v|)$, so these controls hold by first exit. This also verifies the retained-component assertion throughout the step. The final formula uses $\operatorname{Im} g(\mathrm i)=1-2t+O(\ell^3)$ and $|g'(\mathrm i)|=1+2t+O(\ell^3)$. A short step must end, since the finite exploration cannot terminate with both marks still separated.

Now let $f(w;x,v)$ be the harmonic measure of the arc from $x$ to $v$ in this chart. Up to the locally constant integer fixing its value in $(0,1)$, it is
$$
             \pi^{-1}\operatorname{Im}\log((w-v)/(w-x)).
$$
Use the continuous prescription at infinity. For $x=0$ the two probe comparisons give
$$
             0=E[X-2t/v]f_x+
                    \tfrac12 E[X^2-4t] f_{xx}+O(P\ell^3).       \tag{H9}
$$
Indeed use the martingale (H1) at the lattice sites nearest the inverse images of $\mathrm i$ and $1+\mathrm i$. Both probes remain in a fixed centered subdisk of radius less than $3/4$, and rounding costs $O(1/r)$ by distortion. By (H4) we may replace their discrete harmonic measures by the continuum ones to error $O(\ell^4)$. Insert (H8) and Taylor expand. The transport of $w$ and $v$ contributes $-(2t/v) f_x-2t f_{xx}$ by direct differentiation. Derivatives involving $v$ remain bounded near infinity by using $1/v$ there.

Here $f_x=\pi^{-1}\operatorname{Im}(1/w)$ and $f_{xx}=\pi^{-1}\operatorname{Im}(1/w^2)$. At $\mathrm i$ the second is zero and the first is nonzero. At $1+\mathrm i$ the second is nonzero. Hence both expectation coefficients in (H9) are $O(P\ell^3)$. The harmonic measure increment $Y=h'-h$ at the site itself is
$$
       Y=-(X-2t/v)/\pi+O(P\ell^3),\qquad
       E Y=0,\qquad \pi^2 E Y^2=E\tau+O(P\ell^3).                \tag{H10}
$$
These are conditional estimates. They give
$$
    |E(W'-W)|\le C r^{-1/2}P\ell^3,\qquad
    E\tau\ge c\ell^2\Pr(\text{no interruption})-C P\ell^3.       \tag{H11}
$$
In the first inequality expand $e^{\tau/2}\sin(\pi(h+Y))$. The angle variance cancels the time term. In the second use the lower bound on $X^2+t$ and (H9).

Repeat short steps until this part ends. The expected number is $O(\ell^{-2})$ since the sum of $\tau$ is bounded by an absolute constant by (H5), and there is at most one interrupted step. Sum the second bound of (H11) first, with optional deterministic truncation. Thus during one such part the expected signed change of $W$ has absolute value at most
$$
                         C r^{-1/2}\ell^{1/2}.                    \tag{H12}
$$

## 2. Small harmonic measure

Now start with $m<d$ and run until $m\ge d$, the stage ends, or the site freezes. Use $h$ for the initially smaller color, exchanging the two if needed. Throughout this part, including its endpoint, $h\le 2d$, since every single triangle has increment $O(r^{-c})$ by (H1) and (H4). In particular $h=0$ if freezing occurs. Write subscripts $s,f$ for start and finish.

The absolute value of the expected change of $W$ in this part is at most
$$
                         C d\,r^{-1/2} h_s .                       \tag{H13}
$$
First keep $S_s$ fixed in the definition of $W$. Since $\sin(\pi h)=\pi h+O(d^2 h)$ and $E h_f=h_s$, the error is at most $C r^{-1/2} d^2 h_s$. On live endings, $\log(S_s/S_f)$ is bounded by a constant and by $C(L_s-L_f)+O(r^{-c})$ by (H4)–(H5). Thus replacing the radius additionally costs at most
$$
       C r^{-1/2} E[h_f(L_s-L_f)+r^{-c}h_f]
                               \le C r^{-1/2}(d+r^{-c})h_s.
$$
Here $L_s-L_f\ge0$ even on freezing, and (H3) bounds its expectation. Take $\theta$ smaller than $c$. This proves (H13). The estimate avoids dividing by very small angles in a conformal chart.

## 3. Relative estimate and iteration

In a stage from $S_s\in(r,2r]$ down to $r$, begin with §1 if $m_s\ge d$ and §2 otherwise. Each §1 part stops on reaching $m<d^2$ or the end of the stage. Each §2 part stops on reaching $m\ge d$ or the end. On a §2 start with value $m'$ the probability of running another §1 part is at most $m'/d$ by the nonnegative harmonic martingale. After the first §1 part this is at most $d$. Consequently the expected number of §1 parts is at most $C\min(1,m_s/d)$. The expected sum of the initial minority values of all §2 parts is bounded by $m_s+C d^2\min(1,m_s/d)$. Thus (H12)–(H13) give the full stage estimate
$$
          |E W_f-W_s|\le C(d+\ell^{1/2}/d) W_s
                                  \le C r^{-c'} W_s
$$
for some absolute $c'>0$, using $\sin(\pi h)\asymp m$. It remains valid for any earlier adapted interruption, with the same argument. In particular no terminal angle restriction is needed.

For (H7) apply this successively to radius levels halving from $S_0$, with a last level at $r$. Overshoots only decrease the next starting radius, so each nonempty stage starts within its allowed range. On frozen paths both sides of subsequent estimates are zero. The sum of the error powers is $O(r^{-c'})$, proving (H7) by multiplication of the upper and lower bounds. The same proof works with any extra stopping rule up to $T_r$.
