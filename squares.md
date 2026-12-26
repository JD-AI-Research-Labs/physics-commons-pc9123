# A second moment estimate using the walk Green function

This estimate uses only [(H1)–(H7)](stages.md) and [(H14)](survival.md). We work at unit spacing. Let $A$ be any finite set of interior sites of diameter at most $C_0 L$, with initial conformal radii between $c_0 L$ and $C_0 L$. Write $I_z$ for the indicator that the explorer tests $z$. We prove
$$
      E\left(\sum_{z\in A} I_z\right)^2
            \le C \sum_{z,w\in A}\frac1{\sqrt{L(1+|z-w|)}}.       \tag{M1}
$$
In particular on a fixed interior patch at mesh $1/L$, multiplying the count by $L^{-3/2}$ gives uniformly bounded second moments. The same holds for the number of traversed triangles centered in that patch, by counting their vertices in a slightly larger patch. This is a bound for sums and does not require estimating two-point probabilities individually.

## 1. The cost of the linear martingale terms

For each site write $L_z=G_D(z,z)$ as in [setting §2](setting.md), using $L$ without a subscript only for the size parameter. Use the adjusted radius
$$
               S_z^*=\exp\{(L_z-C_{\mathbb T})/c_{\mathbb T}\},
             \qquad W_z^*=(S_z^*)^{-1/2}\sin(\pi h_z).
$$
Thus $S_z^*/S_z=1+O(S_z^{-c})$ on live states at large radius by (H4), and the weight is zero on freezing. Stop each process at its own $T_s(z)$ for a deterministic cutoff $s$ larger than an absolute constant. Its linear martingale term at a triangle is
$$
               D_z=\pi(S_z^*)^{-1/2}\cos(\pi h_z)\,\Delta h_z,
$$
using values just before the triangle and setting $D_z=0$ after stopping. We claim
$$
       \left\|\sum_{\text{triangles}}\sum_{z\in A}D_z\right\|_2^2
             \le C\,\mathcal B,\qquad
       \mathcal B=\sum_{z,w\in A}\frac1{\sqrt{L(1+|z-w|)}}.       \tag{M2}
$$

For two live sites the exact decrement in the killed walk Green function on a query at $y$ is
$$
                G_D(z,w)-G_{D\setminus\{y\}}(z,w)
                          =p_z p_w G_D(y,y),                    \tag{M3}
$$
by the same hitting and reversal argument as (H2). Here $p_z$ is the probability from $z$ of visiting $y$ before the old boundary. As in (H2) the right-hand Green function uses the old interior graph with the new site grounded. If both sites continue live they are in the same retained component, and (M3) telescopes exactly. On the final step in any joint interval its new Green function is nonnegative, which suffices. Deterministic triangle steps have zero decrement.

We record two Green function estimates at $d=|z-w|\ge1$. First,
$$
                 G_D(z,w)\le C(1+\log_+(S_z/d)).
$$
Indeed it equals the expected potential kernel at the exit site measured from $w$, minus the potential kernel at $z-w$. Use [setting §3](setting.md), the triangle inequality and the logarithmic tail integral of the exit distance relative to $S_z$ from the outward annular estimate there. Second, if $S_z,S_w\le C_1 d$, then
$$
                   G_D(z,w)\le C(C_1)\frac{\sqrt{S_z S_w}}d.     \tag{M4}
$$
Use the Markov property from $z$ to first distance $d/5$ and then, reversing the Green function, do the same from $w$. Distances between the resulting sites are at least $d/3$ for large $d$, and their wall distances are at most $C d$. The first estimate then bounds the middle Green function by a constant. Each escape probability is at most $C\sqrt{S_x/d}$ from $x=z,w$ by [Lawler and Limic, Theorem 1](https://arxiv.org/pdf/math/0403309#page=3). Indeed triangular walk generates a two-dimensional lattice, is centered and has bounded steps. Start its annular test just beyond a nearest wall vertex and take a connected chain of wall and exterior vertices running to infinity, meeting every radial band of a fixed integer width beyond that start. Such a chain exists by the Jordan polygon and the lattice triangulation. Extend the test set arbitrarily at smaller radii as the theorem only tests its annular restriction. A walk surviving to distance $d/5$ avoids this restriction out to $d/10$. For bounded ratios use the trivial bound, and for bounded $d$ absorb constants. This proves (M4).

To prove (M2) use orthogonality across triangle times. At one time the absolute conditional contribution for $z,w$ is bounded by
$$
                        C p_z p_w/\sqrt{S_z S_w}
$$
by (H1). Divide the live times before either stop into dyadic radius ranges $S_z\in[u,2u)$, $S_w\in[v,2v)$. Each pair of ranges occurs in a single time interval by monotonicity of the radii. Its chance of occurring is at most $C\sqrt{\min(u,v)/L}$ by (H14), using one for comparable scales. Within the interval sum $p_zp_w$ using (M3) and the initial Green function there. For $\max(u,v)\le 16d$ this gives a contribution to the expectation bounded by
$$
                        (C/d)\sqrt{\min(u,v)/L}.
$$
Summing the two geometric series costs $C/\sqrt{Ld}$, since $\sum_{u\le v}\sqrt u\le C\sqrt v$ on dyadic scales. When $\max(u,v)>16d$ the two scales must be comparable by the quarter theorem and the distance triangle inequality at the two sites. With $u$ the larger scale the contribution is then at most $C(1+\log(u/d))/\sqrt{uL}$ by the first Green bound, again summing to $C/\sqrt{Ld}$. On the diagonal $z=w$ sum $p_z^2$ in each dyadic interval by (H2). The sum there is bounded by a constant using (H4) up to the last step and adding at most one for that step. The contribution $C\sqrt{u/L}/u$ sums to $C/\sqrt L$. This proves (M2).

## 2. A small remainder on one stage

Fix a large constant $K$ and a stage descending in radius from $Ks$ to $s$. It begins on first reaching $Ks$ alive. An initial radius already below $Ks$ gives the empty prefix, and if already below $s$ the stage has no increments. Conditional on the starting history, sum the remainders
$$
                  E_z=\sum_{\text{stage}}(\Delta W_z^*-D_z).
$$
The following estimates are uniform on starting alive:
$$
           |E_z|\le C_K s^{-1/2},\qquad
           E[|E_z|\mid\text{start}]\le C_K s^{-1/2-c}.            \tag{M5}
$$
An absent stage has zero remainder.

In fact the individual terms $e_i$ in the sum satisfy $|e_i|\le C_K s^{-1/2}p_z^2$ by Taylor expansion and (H1)–(H2), since the log adjusted radius changes by at most $C p_z^2$. The sum of the $p_z^2$ is deterministically bounded by $C_K$ using (H2) and (H4) as for the diagonal above, and their maximum is $O(s^{-c})$ by (H4). At any time after triangle $i$ within the stage, the conditional **signed** expectation of the remaining sum is bounded by $C_K s^{-1/2-c}$ by (H7) from that state. Indeed the linear terms have zero conditional means, and replacing the exact radius by the adjusted one in both endpoint weights costs at most this much by (H4)–(H5). Therefore
$$
  E\left[\left(\sum_i e_i\right)^2\ \middle|\ \text{start}\right]
      \le E\left[\sum_i e_i^2 + C_K s^{-1/2-c}\sum_i |e_i|
                          \ \middle|\ \text{start}\right]\le C_K s^{-1-c}.
$$
For each cross term condition just after the earlier increment. Cauchy–Schwarz proves (M5) with a possible reduction of $c$.

## 3. Closing the estimate by the order of stopping times

Let $Q_s=s^{-1/2}\sum_{z\in A}\mathbf1_{\{T_s(z)\ {\rm live}\}}$ and $Z_s=\sum_{z\in A}W_z^*(T_s(z))$. The estimates above imply
$$
      \left\|\sum_{z\in A}E_z\right\|_2\le C_K s^{-c}\|Q_{Ks}\|_2,
              \qquad
      \|Q_s\|_2^2\le C_K \|Q_{Ks}\|_2\|Z_{Ks}\|_2.                \tag{M6}
$$
Here the second bound is used only when $s$ is sufficiently small compared with the minimum initial radius. Take $K$ larger than twice the factor in (H14).

To see the first bound, order each pair of stage starts, with ties broken deterministically. On both starting alive and $z$ starting first, use the deterministic bound for $|E_z|$, whether or not its stage has been completed by the second start. The event that $z$ started alive first is known at the second start. Use the conditional bound for $|E_w|$ there. Thus the product expectation costs at most $C_K s^{-1-c}$ times the probability of both starting alive. Sum over pairs to obtain the first bound after taking a square root and decreasing $c$. For the second estimate, again consider the pair with $z$ starting first. Ignore whether $z$ survives the stage. Given the second start, the chance of $w$ surviving is at most $C\sqrt s W_w^*$ there by (H14), since the radius at entrance is at least $Ks/2$ by (H5) when starting initially above $Ks$. Summing gives $E Q_s^2\le C_K E[Q_{Ks}Z_{Ks}]$. This applies also to the diagonal with the same bound.

Take deterministic levels $s_j=S_{\rm top}K^{-j}$ with $S_{\rm top}=C_0 L$ and end at the last $s_j\ge s_*$ for a large fixed $s_*$. By (M2) and (M6),
$$
       \|Z_{s_j}\|_2
            \le C\mathcal B^{1/2}
                   + C_K\sum_{i=1}^j s_i^{-c}\|Q_{s_{i-1}}\|_2 .
$$
Here the initial weights cost at most $C|A|/\sqrt L\le C'\mathcal B^{1/2}$ by the diameter assumption. At levels with $Ks_j$ above the minimum initial radius use the same deterministic bound up to constants for $Q_{s_j}$. Thus the second estimate in (M6) gives
$$
         \max_j\|Q_{s_j}\|_2\le C_K\big(\mathcal B^{1/2}+
                                                \max_j\|Z_{s_j}\|_2\big).
$$
Since $\sum_j s_j^{-c}\le C_K s_*^{-c}$, choose $s_*$ large to absorb this term. Both maxima are bounded by $C_K\mathcal B^{1/2}$. Every tested site had to reach the last level alive, and the last level is at most $K s_*$. This gives (M1). For bounded $L$ use a larger constant and the trivial bound.
