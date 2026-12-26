# Reverse chordal flow at a small imaginary starting point

Let $B$ be standard real Brownian motion and use the same path for all $z\in\mathbb H$ in
$$
      dZ_t(z)=2\,dB_t-2\,dt/Z_t(z),\qquad Z_0(z)=z .
$$
These are centered reverse Loewner maps for $\kappa=4$. For each continuous driver the integral equations after subtracting the driver are ordinary differential equations. The imaginary part is nondecreasing. Thus on every finite interval the maps are holomorphic by analytic dependence and injective by uniqueness, also running back from any common terminal value.

Fix $0<a\le1/8$ and let $0<\lambda<1$ be sufficiently small. Except on an event of probability at most $C_a\lambda^{\min(2a,1/32)}$, simultaneously for $1/4\le t\le1$,
$$
  \operatorname{Im} Z_t(i\lambda)>\lambda^a,\qquad
  |Z_t(i\lambda)|<\lambda^{-a},\qquad
  |Z'_t(i\lambda)|\le\lambda^{1/4}.                            \tag{B1}
$$
In particular $\lambda|Z'_1(i\lambda)|\le\lambda^{5/4}$. The prime denotes the derivative in the initial point. On the same event, uniformly on
$$
          \operatorname{Im}z\ge\lambda^{1+a},\qquad
                            |z|\le\lambda^{1-a},
$$
we have
$$
 \begin{aligned}
 |Z_t(z)-Z_t(i\lambda)|&\le C\lambda^{5/4-6a},\\
 c\lambda^{5a}|Z'_t(i\lambda)|
       \le |Z'_t(z)|&\le C\lambda^{-9a}|Z'_t(i\lambda)|
                         \le C\lambda^{1/4-9a}.                 \tag{B2}
 \end{aligned}
$$
In particular the image has imaginary part at least $\lambda^a/2$ and modulus at most $2\lambda^{-a}$ there. Taking $a<1/36$ also gives uniform derivative decay on this set.

## 1. Height time

Write $X+iY=Z_t(i\lambda)$ and use $s=\log(Y/\lambda)$ as time. In this clock $W_s=X/Y$ satisfies
$$
  dW_s=\sqrt{2(1+W_s^2)}\,d\widetilde B_s-2W_s\,ds,\qquad
  t(s)=\frac{\lambda^2}{2}\int_0^s e^{2v}(1+W_v^2)\,dv,        \tag{B3}
$$
by $ds=2\,dt/(X^2+Y^2)$ and Brownian time change. This clock can equivalently be constructed first on $[0,\infty)$, since the diffusion coefficients are Lipschitz and $t(s)$ increases to infinity. Inverting then gives the stated original flow in law. The generator is
$\mathcal L=(1+w^2)\partial_{ww}-2w\partial_w$.
Starting from zero we have $\mathbb E W_s^2=1-e^{-2s}$ by the moment equation $\mathcal L w^2=2-2w^2$. The usual finite-time moments hold by linear growth of the coefficients.

Write $L=\log(1/\lambda)$ and $s_*=(1-a)L$. Then
$\mathbb E t(s_*)\le\lambda^{2a}/2$.
Markov's inequality gives $t(s_*)<1/4$ except with probability at most $2\lambda^{2a}$, proving the height lower bound. On $0\le t\le1$, $Y^2\le\lambda^2+4t$, and $|X|\le4\sup_{v\le1}|B_v|$ since the drift opposes the sign of $X$ on every excursion from zero. The Gaussian maximum tail gives the modulus estimate with failure smaller than any power of $\lambda$.

## 2. Derivative

Differentiating the flow and taking real parts gives
$$
        \log|Z'_{t(s)}(i\lambda)|
                  =\int_0^s\frac{W_v^2-1}{W_v^2+1}\,dv.
$$
Use $f(w)=\log(1+w^2)$. The identities
$$
 \mathcal L f=-2-4\,\frac{w^2-1}{w^2+1},\qquad
         2(1+w^2)f'(w)^2\le8
$$
give by Itô's formula
$$
        \log|Z'_{t(s)}(i\lambda)|
                  =-s/2+\big(M_s-f(W_s)\big)/4,\qquad
                      \langle M\rangle_s\le8s
$$
with a continuous martingale starting from zero. The exponential supermartingale with coefficient $1/8$ gives
$$
     \Pr\big(\exists s\ge0:\ M_s\ge s/2+L/4\big)\le e^{-L/32}.
$$
Off this event the logarithmic derivative is at most $-3s/8+L/16\le-L/4$ for every $s\ge s_*$. This proves (B1) uniformly in physical time.

## 3. Distortion

Use $w=(z-i\lambda)/(z+i\lambda)$. Then
$$
     1-|w|\ge 2\lambda\,\operatorname{Im}z/|z+i\lambda|^2
                      \ge\tfrac12\lambda^{3a},
      \qquad
        \tfrac12\lambda^{-1+2a}\le |dw/dz|\le 2/\lambda.
$$
The map $w\mapsto Z_t(i\lambda(1+w)/(1-w))$ has derivative of modulus $2\lambda|Z'_t(i\lambda)|$ at zero. Apply the disk growth and distortion theorems with growth factor $|w|/(1-|w|)^2$ and derivative factors $(1-|w|)/(1+|w|)^3$ and $(1+|w|)/(1-|w|)^3$. These give (B2).

## 4. All intermediate heights with arbitrarily small exponent loss

Here use an external scale $L\to\infty$ in place of the logarithm notation of §§1–2. Let $\gamma>0$ be fixed, $L^{-\gamma}\le\lambda\le1$. For every fixed $a>0$, except with probability $O_{a,\gamma}(L^{-c(a,\gamma)})$ with $c(a,\gamma)>0$, simultaneously for $\lambda\le x\le1$ and $1/4\le t\le1$,
$$
 \begin{split}
 \operatorname{Im} Z_t(ix)&\ge L^{-a},\qquad |Z_t(ix)|\le L^a,\\
 x^{1/2}L^{-a}\ &\le |Z'_t(ix)|\le x^{1/2}L^a .                 \tag{B4}
 \end{split}
$$

To see this put $b=a/10$. First restrict $x$ to the dyadic grid from one down to the first point at or below $\lambda$. With failure $O((1+\log L)L^{-2b})$, each of these starting points has height at least $L^{-b}$ by time $1/4$. For $x<L^{-b}$ apply (B3) from $x$ up to $s=\log(L^{-b}/x)$, whose expected physical time is at most $L^{-2b}/2$. For larger $x$ use monotonicity in time. The common Brownian maximum bound in §1 gives $|Z_t(ix)|\le L^b$ for all these points with smaller failure. At the physical times of interest this yields
$$
   |s-\log(1/x)|\le b\log L,\qquad
   f(W_s)=2\log(|Z_t(ix)|/Y)\le4b\log L .
$$
For each grid point the height clock up to time one never exceeds $\log(\sqrt5/x)\le (\gamma+1)\log L$ for large $L$. By the two-sided exponential martingale bound in §2,
$$
 \Pr\big(\sup_{s\le(\gamma+1)\log L}|M_s|\ge b\log L\big)
           \le 2 L^{-b^2/(16(\gamma+1))}.
$$
Another union bound over the grid and the derivative identity in §2 now bound
$|\log |Z'_t(ix)|-\frac12\log x|$ by $2b\log L$ there. For any omitted height use a grid point within a factor two. Univalent distortion compares the two derivatives up to fixed factors, while Schwarz–Pick for the half-plane compares the imaginary parts and gives a Euclidean displacement bounded by a constant times the grid image height. These fixed factors are absorbed by the available powers of $L$, giving (B4). The estimates use the same path for all starting points and physical times.
