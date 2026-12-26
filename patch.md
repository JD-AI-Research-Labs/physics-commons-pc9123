# Comparison from a common physical patch

The following estimate avoids paying a fixed error every time a scale is reduced by a fixed factor. Use [the one-point notation](profile.md), either local mark $X$, its constant $c_X$, and set
$$
      Q(D,z)=E_D X/W(D,z),\qquad
      \omega(s)=\sup_{S\ge s} Q-\inf_{S\ge s} Q,\qquad
      F(D,z)= E_D X-c_X W(D,z).
$$
Use positive weights for both extrema, and zero for $F$ at zero weight. Then $|F|\le W\omega(S)$ by (G1). In this file and [the rate proof](rate.md) the constants in power bounds may be reduced finitely many times.

Consider two histories with the same oriented tip and the same assignments in $B(z,D)$, using $D$ in this file for a **length**. The disk is interior to both polygons at the start of the histories, which need not have agreed outside the disk. Count as assignments the actual queries and their colors, leaving the unqueried vertices of discarded regions unassigned. Suppose the site remains live in both. Let the nearest current wall vertex in each and both tips have distances from $z$ between $t_0$ and $C_0t_0$, allowing two lattice steps of slack for the tips. Assume the tip connects to $z$ in each current polygon inside $B(z,C_1t_0)$ for fixed $C_1$, and $D/t_0$ is sufficiently large depending on $C_0,C_1$. Constants can depend on fixed $C_0$. Write $t_j=2^{-j}t_0$ down to the last $t_m\ge\sqrt{t_0}$. We claim
$$
 |Q_1-Q_2|\le C\left[t_0^{-a}
          +\sum_{j=0}^{m-1}(t_j/D)^a\omega(c t_j)\right]          \tag{J4}
$$
for $a,c>0$ when both initial weights are at least $c_0 t_0^{-1/2}$ with fixed $c_0>0$. We assume $t_0$ large. **No** lower bound on both harmonic masses is needed at subsequent stops.

## 1. One descent with an exit option

At scale $t=t_j$ use the same geometric assumptions as above with constants enlarged if needed. Stop just before a fresh query within distance $t/2$ of $z$, or just before the first triangle extending strictly beyond distance
$$
                           R=\sqrt{tD}
$$
from $z$, whichever comes first. The target lies outside the disk. Continue to this geometric test even upon discarding $z$, assigning zero to $F,W$ in that case. Until the stop no test of $z$ or incident crossing has occurred. The first type of stop is always live, with nearest wall vertex distance in $(t/2,t/2+1]$ and tip distance $t/2+O(1)$ in the sense of [pair §1](pair.md). Indeed no unqueried vertex in the open region of the lattice ball up to the first such query can have been cut off separately from the other sites there. More explicitly, lattice sites in the closed Euclidean ball are connected to $z$ inside it by strictly distance-decreasing steps. Discarding $z$ before the first query in that ball would therefore discard them all. At live exits the wall vertices still have distance greater than $t/2$. In particular the weights at either kind of stop are bounded by $C t^{-1/2}$, and the radii on live endings are at least $c t$. Using [the interrupted form of (H7)](stages.md) and the continuation rule,
$$
            F_{\rm start}=E F_{\rm stop}+O(t^{-1/2-a}).           \tag{J5}
$$
To use (H7) one can stop at freezing, since the continued values stay zero. Before the stop, while live, the radius is at least $ct$ by the vertex distance.

We need the bound
$$
             E[W_{\rm stop}\,;\ \text{exit}]
                        \le C t^{-1/2}(t/R)^a.                    \tag{J6}
$$
Use [far §§1–3](far.md) starting **at this scale**, with $\rho=\sqrt{tR}$, taking $D/t_0$ large depending on $C_0$. We detail the application because it involves a weight instead of a terminal query. Fix the two components at $z$ in the starting polygon cut at radii $\rho,2\rho$. The starting tip must reach the larger component locally. In the applications this holds at every record by pair §1. At the initial scale use the assumed connection inside $B(z,C_1t_0)$.

The geometric test in far §2 gives either a triangle of exit in a bad exterior component, bounded in probability by $C(\rho/R)^a$ in (F2), or a state through the pre-exit state where the tip joins the target avoiding the smaller fixed component. In the latter case on a live exit, the component at $z$ inside radius $\rho$ at that earlier state has one color on its wall portions. Until then the wall has remained at distance at least $t/2-O(1)$, and contains a point within $C t$ by monotonicity of conformal radius and Koebe. Thus the smaller harmonic measure is at most $C(t/\rho)^a$ by the outward bound. At the first such connection use the martingale for the less likely color chosen then. Its expectation through the geometric stop, restricted to live exits, cannot increase. Multiply by $Ct^{-1/2}$ for the weight there and use the trivial weight bound on the bad-component event. This proves (J6), with a reduced exponent. All estimates at the first connection are made before conditioning on an exit.

## 2. Coupling the stopped paths

On the disk of radius $D/2$ use as majorant the probability of exiting that disk before hitting any common assigned vertex, with zero data at the assignments and data one on the outer lattice boundary except at assignments. Update with every new assignment. This bounds the absolute difference of the two harmonic functions by the maximum principle, extending each function to discarded pieces as in [energy §1](energy.md). Initially the majorant in $B(z,3R)$ is at most $C(R/D)^a$. Indeed a current nearby wall site was assigned in the common disk. The assigned set there contains a connected chain from it to distance $D/2$ up to one step, by following the wall to the target. The usual walk outward bound applies to this chain. Alternatively use [setting §3](setting.md) inside the current polygon for live points and stop at assigned boundary sites. For arbitrary points the same annular circuit proof applies directly to the connected chain.

Take the cutoff in (E4) equal to one up to $R+2$ and vanishing by $2R$, with edge differences bounded by $C/R$. It costs $O((R/D)^{2a})$. Thus along **every** possible common path through the stop, the sum of squared differences of coin probabilities is at most that quantity. All decisions about the next triangle, freshness and the test are common given the trajectory. The entropy estimate of energy §2 couples the stopped trajectories exactly except on probability $C(R/D)^a$. On a common record the hypotheses renew with $t/2$ and with the **original** agreement disk.

Use (J5) in each history. On exits (J6) bounds the contribution of $F$ by $C t^{-1/2}(t/R)^a\omega(ct)$. On a mismatch the absolute contribution from non-exit endings is at most $C t^{-1/2}(R/D)^a\omega(ct)$. Recur only on common records, comparing the two new $F$ values directly. The subprobability of reaching a common scale $t_j$ from $t_0$ is at most $C\sqrt{t_j/t_0}$ by the ordinary one-site approach estimate of pair §1 in **one** marginal. Fresh marginal continuations preserve that law. This avoids multiplying a sequence of constants over scales.

## 3. Last comparison

At $t=t_m$ the same stop on exiting $B(z,R)$ can be used **without** stopping at a smaller record. The energy comparison of §2 is still valid. The contribution of either mark after this exit has expectation at most $C t^{-1/2}(t/R)^a$. To see this, repeat [far §§2–3](far.md) starting with the already achieved scale $t$ instead of paying to reach its first record. Here are the details of the change in scale. Split by the deepest subsequent dyadic approach at scales $s=t/2,t/4,\ldots$ before the first exit, down to a fixed large last level. Include an initial level $s=t$ for no such approach. The cost through level $s$ is at most $C\sqrt{s/t}$ by pair §1. For the initial level the tip-to-site connection and nearby wall bound hold by the starting hypotheses. At all subsequent levels they hold by the record definition. At each level use $\rho_s=\sqrt{sR}$. The target lies outside $2R$. On a first connection as in far §2, the conditional cost of any later local traversal is at most $C s^{-1/2}(s/\rho_s)^a$ by (F3), including the last level after a possible query. Otherwise multiply the probability $C(\rho_s/R)^a$ from (F2) by the ordinary remaining cost $C s^{-1/2}$ at exit. Only necessary conditions observable through these stops are used. The inner ball remains unqueried before a deeper level unless at the last one. Summing the resulting bounds $C t^{-1/2}(s/R)^{a/2}$ gives the stated estimate with a reduced exponent.

Here $R/D$ and $t/R$ are $O(t_0^{-1/4})$. Apply the log likelihood argument of [profile §4](profile.md) to the entire common test region before exit, by the pathwise square estimate. It gives relative likelihood error $O(t_0^{-a})$ except on probability at most $C\exp(-c t_0^a)$ under either law, after reducing $a$. The expected local marks are at most $C t^{-1/2}$ by (H16). Hence their expectations differ by at most $C t^{-1/2}t_0^{-a}$ including the errors after exit.

At every common start used above,
$$
                  |W_1-W_2|\le C t^{-1/2}\big[(t/D)^a+t^{-a}\big].          \tag{J7}
$$
For harmonic measures use the majorant at $z$ as in §2, now from starting distance $O(t)$. For the logarithms of conformal radii use discrete Green functions, avoiding any comparison of polygon edges formed in deterministic steps. The triangular walks agree up to the first assigned vertex or leaving $B(z,D/2)$. Until then they stay in the current polygon, as all wall vertices there are assignments. Starting at $z$, an assigned site hit directly from an interior site is on the current wall. Thus the probability of reaching that outer circle is $O((t/D)^a)$. Subsequent exit log distances have the outward power tail from the nearby connected wall, and are bounded below by $\log(ct)$. Integrating the tail from $D/2$ and absorbing a factor $1+\log(D/t)$ gives a difference of expected log distances $O((t/D)^a)$ after reducing $a$. The potential kernel and (H4) in [setting](setting.md) yield the log-radius comparison up to an additional $O(t^{-a})$ term.

It follows that at the last scale the two $F$ values differ by at most $C t_m^{-1/2}t_0^{-a}$. Multiply this by the subprobability from §2. Sum (J5) and the costs of exits and mismatches with the corresponding subprobabilities. The sum of $t_j^{-a}$ is $O(t_0^{-a/2})$. We obtain the right side of (J4) multiplied by $C t_0^{-1/2}$ for the difference of the original $F$ values. Finally divide by the original weights using their assumed lower bounds. The cost of the different denominators is bounded by (J7) at the initial scale times $C t_0^{1/2}\omega(c t_0)$, absorbed in (J4). This proves the claim.
