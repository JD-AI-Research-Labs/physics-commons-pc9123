# Returning locally after a record at another site

Keep the notation $B,D_*,H,N,r_i$ and the records of [switches](switches.md), in lattice units. Fix a site $z$ among the $n$ sites and a constant $a\ge 1$. Choose the last ordinary scale with $s_*>100(a+2)$ sufficiently large. With constants allowed to depend on $n,a$, we have
$$
 \Pr\left\{
 \begin{array}{l}
  B,\ \text{a record at another site after } T_z(r_N),\\
  \text{then a traversed triangle meeting }B(z,a)
 \end{array}\right\}
                         \le C D_*^{-n/2-c}.                       \tag{F4}
$$
This includes both ordinary and test records at the other sites. We need the assertion only when $D_*$ is large enough for the scales to exist. The local visit may occur after the actual query of $z$, including after all other queries.

## 1. Using an interruption after the last ordinary level

Fix a word of $p$ runs as in [switches §3](switches.md). Its probability has the bound
$$
      C^p\,2^{-n(N+2)/2}\prod_{\text{interrupted ends }j}2^{-c i_j/n}.
                                                                    \tag{F5}
$$
If the run at $z$ ends at $N$, reserve half of its depth exponent for (F4). The remaining product is summable as in switches §3. Hence assume that the record at $N$ and the test of $z$ are consecutive. The intervening record in (F4) occurs **after** the test in this case.

Specify an index in the word of individual records for a record after that test, at a site other than $z$, such that the required local traversal is after this record and before the next record, if any. Such an index exists by taking the last record before the traversal. As usual the record refers to the state just before its triangle update. The triangle of a record at another site cannot meet $B(z,a)$ by separation. The choice costs at most $n(N+2)$ possibilities. Split the run there if necessary.

We prove for each such choice a second bound on the event in (F4) with this word,
$$
                        C^p 2^{-n(N+2)/2} 2^{-c' N}              \tag{F6}
$$
for $c'>0$. Take the geometric mean with (F5). As in switches §3 the remaining depth exponents, now halved, make the sum over words finite after absorbing all constants per run. The factor $n(N+2)$ is absorbed by reducing the exponent in $2^{-c'N/2}$, proving (F4) since $2^N\asymp D_*$.

## 2. A fixed component

Pay ordinary costs through $T_z(r_N)$. At this state write $D_0$ for the current polygon and take a generic $\rho$ between $\sqrt H$ and $2\sqrt H$, avoiding tangencies, vertices and edge midpoints on the circle. Put $C_0$ equal to the component of $z$ in $D_0\cap B(z,\rho)$ and keep it fixed even if $z$ is no longer live. It contains $B(z,a+3)$. The tip reaches $z$ through $C_0$ by [pair §1](pair.md).

For the upper bound we ignore the cost of the single test record at $z$, absorbing a factor $\sqrt 2$. Require it to be the very next record. From $T_z(r_N)$ until the specified index, monitor successive runs at other sites as in [switches §2](switches.md), ending the last run at that index. In the first such run start monitoring already at $T_z(r_N)$, including the intervening test of $z$. For the current run at $w$ check at each state whether $w$ connects to the target inside the current polygon avoiding $C_0$. Stop at the first failure if any. Throughout the test stop unsuccessfully if the predicted order is lost, a site needed for a future record is no longer live, or the current polygon contains no open point within $a+2$ of $z$. The last condition is necessary since the specified local triangle must remain available. In particular a wall vertex stays within $r_N+a+5$ of $z$. Indeed join the nearby open point to a wall vertex of $D_0$ within $r_N+1$ of $z$ and use the first boundary hit. No liveness of $z$ after its own query is needed.

At the first failure the tip and target have a path avoiding the component of $w$ outside the closed $2\rho$-ball about $z$. Both are far enough from $w$ for the version of (P5) in switches §1. We justify these statements for the fixed set.

* At the very first state the tip reaches $C_0$ locally. Use a tip-to-target path, taking the tail from its last departure from $\overline{C_0}$ and reaching that departure through the small region, as in [far §2](far.md). A meeting of the tail with the exterior component would connect $w$ to the target avoiding $C_0$.
* At the start of a subsequent run the preceding run ended at a different site with its connection still present. The tip connects locally to that site. The resulting tip-to-target path avoids $C_0$ and must therefore miss the excluded exterior component too. Separation of the two sites puts this tip far from $w$.
* When a connection is lost at an update, use the contacting triangle argument of [pair §4](pair.md). An old path avoiding $C_0$ meets the removed triangle. Its initial and terminal open pieces up to first and from last contact are retained since they lead to $w$ and the target. Near the new side or two sides facing the retained polygon, they could be joined again unless the triangle is within distance one of $C_0$. Use paths in general position as in that proof. Locally inside the current open polygon the boundary of $C_0$ lies on the generic circle, and a contact with that boundary can be moved slightly outward. Thus the new tip is within $2\rho$ of $z$, and it can join the final piece by the same short detour. The final piece misses the excluded exterior component by failure of the connection.

In all cases the failure is strictly before the run end because a record there puts the tip near $w$. Hence the failure estimate of switches §2 applies verbatim using the nearby wall just proved. Specifically if the affected run has $j$ records, first radius $s_0$ and last radius $s$, its cost from its start is bounded by the sum over dyadic $s\le v\le2|w-z|$ of
$$
 C\min(1,\sqrt{v/s_0})\sqrt{s/v}
       (v/|w-z|)^c(\rho/|w-z|)^c
                 \ \text{giving at most}\quad
                 C'2^{-j/2}(\rho/D_*)^c .
$$
Here a test record uses radius one and (S3). Including the pending test at $z$ in the first monitoring interval causes no change to the distance estimate for $w$. The other runs, including any remaining portion of a split run, use their ordinary estimates. Ignore the local visit in this case. Summing over the possible failure runs costs at most a factor $p+1$.

## 3. If all connections hold

At the specified index the tip can connect to the target avoiding $C_0$, via the site of that record. Every component in the current polygon inside the $\rho$-ball meeting $B(z,a+2)$ is contained in $C_0$. Its wall contacts inside the ball have one color. By [far §3](far.md) the conditional chance of a later local traversal is at most $C \rho^{-c}$, even though $z$ has already been tested. Indeed the traversal requires a fresh local query from this state. Every still-live candidate has a nearby wall by §2, so the smaller harmonic mass costs $C\rho^{-c}$ by the outward estimate, and testing costs at most six times that by (H1).

Stop at the first such traversal, requiring no further record before it. Give the remaining runs their ordinary costs from this stop. For a suffix of a split run its first pending radius has not been reached, so the same bound applies, with the usual trivial estimate for a single remaining test. Thus we multiply the ordinary costs by the gain just obtained. No future order or success is conditioned on at the connection test. Both this gain and the gain in §2 imply (F6), as $\rho\asymp 2^{N/2}$ and $D_*\asymp 2^N$. This completes the proof.
