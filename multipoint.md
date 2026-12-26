# Ordered multipoint Green functions for the harmonic explorer

Assume marked kernel convergence as in [interior §1](interior.md). For any fixed $n\ge1$ let $x_i=x_i^\delta$ be lattice sites tending to **distinct** $z_i\in D$. Write $t_i$ for the query step at $x_i$, using infinity on a miss. Let $a_4$ be the single-point Euclidean Green constant of [interior §1](interior.md) and $c_I$ the lattice coefficient in [(G1)](profile.md). Then
$$
      \lim_{\delta\downarrow0}\delta^{-n/2}
                  \Pr(t_1<t_2<\cdots<t_n<\infty)
          =\left(\frac{c_I}{\sqrt2\,a_4}\right)^n
                    \widehat G_D(z_1,\ldots,z_n).                  \tag{Z1}
$$
Here $\widehat G$ denotes the **ordered** chordal $\mathrm{SLE}_4$ Green function with Euclidean distance normalization. Summing over permutations gives the unordered version. In particular,
$$
       \lim_{\delta\downarrow0}\delta^{-1}\Pr(I_{x_1}I_{x_2}=1)
              = \frac{c_I^2}{2a_4^2} G_D^{(2)}(z_1,z_2).           \tag{Z2}
$$
The convergence is locally uniform in the distinct interior locations. No microscopic coalescence limit is asserted.

## 1. Continuum input

Use [Rezaei and Zhan, §§2.4 and 4, Theorems 4.1 and 4.2](https://arxiv.org/pdf/1607.03840#page=17). In the half-plane, $\widehat G$ is the limit for the ordered first entries into balls of radii $r_i\downarrow0$ of their joint probability divided by $\prod_i\sqrt{r_i}$. It is continuous at distinct interior locations. In a marked domain use the chart $F$ to $\mathbb H$ and multiply the half-plane value at the images by $\prod_i |F'(z_i)|^{1/2}$. The single-point function is the Euclidean Green function $G_D$. For $n>1$ the recursion is
$$
      \widehat G_D(z_1,\ldots,z_n)
         = G_D(z_1)\ E_{z_1}^*
                    [\widehat G_{D^*}(z_2,\ldots,z_n)],             \tag{Z3}
$$
where $D^*$ is the remaining domain after the two-sided radial path from the starting mark through $z_1$, stopped there with the same target. See [the rooted-law conventions](rooted.md). In (Z3), conformal transport of the remaining function uses precisely $j=2,\ldots,n$. The product in the definition of the transported function on p. 18 of arXiv:1607.03840v3 starts at $j=1$ in print. The induction in [§5.1, p. 23](https://arxiv.org/pdf/1607.03840#page=23) applies it to the $n-1$ remaining balls, with exactly those remaining radius factors. Equivalently, (Z3) uses the conformal weights at the arguments of the remaining Green function, with the weight at $z_1$ already included in $G_D(z_1)$.

## 2. Passing through the first query

Induct over $n$, proving the result along **every** convergent sequence of marked polygons and points. The base case follows from (G1), (H4) and $G_D=\sqrt2\,a_4 W_D^{\,c}$ in the notation of interior §1.

Condition on $I_{x_1}=1$. From the marked polygon immediately after that query let $Y_\delta$ be the ordered test probability for the remaining sites, multiplied by $\delta^{-(n-1)/2}$, or zero if any of them is no longer live. The domain Markov property gives exactly
$$
 \delta^{-n/2}\Pr(t_1<\cdots<t_n<\infty)
         =\delta^{-1/2}\Pr(I_{x_1}=1)\, E[Y_\delta\mid I_{x_1}=1].
                                                                    \tag{Z4}
$$
In this conditioned law the marked polygons converge to $D^*$ by [the single-site conditioning argument](rooted.md). All other limiting points are interior to the slit domain almost surely. Therefore the induction hypothesis gives
$$
        Y_\delta\ \Longrightarrow\quad
                 (c_I/(\sqrt2\,a_4))^{n-1}
                           \widehat G_{D^*}(z_2,\ldots,z_n).
$$
Indeed, on a representation with almost sure convergence of the normalized inverse disk maps and circle marks based at $z_2$, apply the deterministic sequential hypothesis separately at each outcome of convergence. One may use the limiting base point itself, not necessarily a lattice site. If that point is lost use a cemetery state as in rooted §1. Local uniform convergence of the univalent inverse maps implies kernel convergence about the base point, and the separated circle marks give the required marked charts.

It remains to pass to expectations. Here ordinary convergence of the slit domains alone could lose very small wall distances. Write $\Delta$ for the minimum of the other sites' physical wall-vertex distances **just before** the first query, on histories where they are all live immediately after. The one new wall vertex is $x_1$ and it is a fixed positive distance from all these other sites, uniformly for small $\delta$. Hence on $\Delta>\eta$ the variables $Y_\delta$ are bounded by $C\eta^{-(n-1)/2}$ by [(S1)](switches.md), for small fixed $\eta$. On $0\le\Delta\le\eta$,
$$
 E[Y_\delta\mathbf1_{\{\Delta\le\eta\}}\mid I_{x_1}=1]
       \le \frac{\delta^{-(n-1)/2}}{\Pr(I_{x_1}=1)}
                   C_n\delta^{n/2}\eta^{c_n}
       \le C'\eta^{c_n}.
$$
Use (Z4) with the history restriction and sum [(S2)](switches.md) over the possible second sites near a wall. Indeed the starting $D_*$ of that estimate is bounded below by a positive constant times $1/\delta$. Histories where a remaining site is unavailable already have $Y_\delta=0$. This proves uniform integrability. Now (Z4) and (Z3) give (Z1). Compact uniformity follows by subsequence extraction and continuity of the continuum functions.
