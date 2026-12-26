# Two sites of the harmonic explorer

Use the [unit mesh and marked polygon convention](setting.md). For an interior vertex $x$, let $d_x$ denote the distance to the nearest boundary **vertex** in the starting polygon. It is comparable to the conformal radius. Suppose $z,w$ are distinct interior vertices, $D=|z-w|$, $m=\min(d_z,d_w)$. Use $\Omega$ for the current starting polygon. We show
$$
      \Pr(z,w\text{ both tested})\le
                \frac{C}{\sqrt m\sqrt{\min(m,D)}} .                \tag{P1}
$$
In particular this is uniform in the starting marks. The proof uses the switching idea of [Rezaei and Zhan, §§3.1–3.2](https://arxiv.org/pdf/1412.3700#page=10). We give the discrete estimates, including the case of a small advance after a long excursion. All upper bounds below also hold if testing is replaced by reaching a fixed sufficiently large last radius, as defined next.

## 1. First approaches

Let $T_x(s)$ be the state **just before** the first fresh query of a site $y$ with $|x-y|\le s$, requiring $x$ still live. The proposed vertex and its freshness are visible before the coin is tossed, so this is a stopping time. Use infinity on failure. When starting with $d_x>s$, the old wall distance at this time belongs to $(s,s+1]$, because $y$ has a neighbor on the old wall and the wall acquires only previously queried vertices. The open segment from $x$ to $y$ is accessible in the remaining domain for large $s$, up to a harmless adjustment near $y$. In fact a wall edge with both endpoints outside the closed radius-$s$ ball could not obstruct this segment. Any intersection would be within $O(1/s)$ of $y$ by the chord bound, whereas an interior lattice site is at least $\sqrt3/2$ from the wall. Thus $x$ connects to the tip in the radius-$(s+2)$ ball, using the proposed triangle.

For a fixed large $s_*$, uniformly over $d_x>s\ge s_*$,
$$
       \Pr(T_x(s)<\infty)\le C\sqrt{s/d_x}.
$$
If $d_x>A s$, with $A$ a sufficiently large absolute constant, there is the stronger bound
$$
       \Pr(T_x(s)<\infty)\le C\sqrt{s/d_x}\min(h_\Omega(x),1-h_\Omega(x)).
                                                                    \tag{P2}
$$
Here and below the subscript of $h$ refers to the current starting polygon. To see (P2), stop first at live conformal radius at most $M s$, with $M$ large fixed, or freezing, as in [(H7)](stages.md). Take $A$ much larger than $M$. A successful approach has already reached this live stop by the distance estimate above. The overshoot in [(H5)](setting.md) is small, so the radius there is at least $M s/2$. By the time of the successful approach the killed diagonal Green function must have dropped by a fixed positive amount by (H4). Thus (H3) bounds the conditional probability of success by $C\min(h,1-h)$ at the stop. Take expectations using (H7) and $\sin(\pi h)\asymp\min(h,1-h)$. For $d_x\le A s$ the weaker assertion is trivial.

## 2. A localized excursion test for small advances

We need an estimate even if $s<d_x\le A s$. Write $l=A s$, take the two marks outside $B(x,200l)$ and let $V$ be the component containing $x$ of the starting polygon intersected with $B(x,100l)$. Suppose all old wall vertices accessible from $V$ in $B(x,50l)$ are white. Accessibility here means approach along the open polygon from $V$, or equivalently membership in $\overline V$ there. Let $E$ consist of the directed edges from such white vertices to interior neighbors. Set
$$
                   M_E=\sum_{(u,v)\in E}h_\Omega(v).
$$
Then
$$
                 \Pr(T_x(s)<\infty)\le C M_E .                     \tag{P3}
$$
This is the excursion test in [Schramm and Sheffield, Proposition 6.3](https://arxiv.org/pdf/math/0310210#page=15) localized to a single component. We detail the localization, as another nearby component could meet both colors.

During exploration keep all old vertices and all newly assigned sites as an absorbing set for walk in the original polygon. On all other sites take the harmonic extension. This agrees with the live values and the frozen monochromatic extensions by [setting §1](setting.md). The sum defining $M_E$, evaluated on the fixed neighbors with these changing harmonic values, is a nonnegative martingale. At any time it is the mass of walks starting along the indicated edges, one unit per edge, that next hit an absorbing black vertex. The walk is allowed to stop at the very first neighbor.

Stop on the first entry of the actual dual trace into the radius-$8l$ disk **in $V$**, using all colors revealed in the entering triangle. One can draw the trace by the dual segments through triangle centers. Its crossing of the disk is decided by that triangle update. On success at $T_x(s)$ the entry must have occurred, by the connection in §1. We claim the sum at entry is bounded below by an absolute positive constant.

Here is the separation detail. Truncate the dual trace at this first entrance and extend it to an old boundary point inside the closed radius-$8l$ disk. Use a straight segment towards $x$ and, if needed, a segment from $x$ toward a nearest old wall vertex, ending at first contact and removing any retracing. The extension avoids the previous trace by the choice of entry in $V$. This makes a simple crosscut of the starting polygon. The trace has its two usual sides. Each newly assigned vertex well away from the extension lies on the side of its color. Indeed it is adjacent to a traversed dual edge with this color on that side and joins that edge through its own dual cell. The possible incomplete final triangle is far from the annulus used below.

Take the ring of lattice edges at graph distance $\lfloor30l\rfloor$ from $x$, a hexagon lying between Euclidean radii $24l$ and $31l$. Its portions inside $V$ are open arcs ending on the old wall. A whole ring inside the polygon is impossible by the nearby old wall and simple connectivity. The number of trace crossings of these arcs is odd. The trace starts outside the ring and ends inside in $V$, and each earlier visit inside the ring in $V$ has both an entrance and an exit. Dual crossings are transverse at edge midpoints. Hence on some such arc with odd parity one end lies on the black side of the crosscut, in the sense of its adjacent interior arc. Traverse from that old white endpoint up to the first trace crossing. All newly assigned vertices en route are black, and the last edge has a black vertex on this side. Thus there is a path on the ring from the old white endpoint to a black vertex with intervening sites unassigned. If these endpoints are adjacent the sum is already at least one.

Otherwise on its intermediate vertices let $p$ be the probability to be absorbed on a reverse edge of $E$, and $q$ the probability of black absorption. There $p+q\ge c>0$. Indeed a walk has fixed positive chance to wind around $x$ within the annulus of radii $15l,45l$ and make a separating loop before leaving the annulus, by the same unrestricted walk estimate as in setting §3. It must then cross the trace, hence meet an absorbing site first. Until absorption it stays in $V$ on the black side of the crosscut, since traversing a primal edge across the trace requires an assigned endpoint. So it hits either the old white wall along the indicated edges or a black vertex. At the two ends of the intermediate path respectively $p\ge1/6$ and $q\ge1/6$. Neighboring values of each probability compare within factor six in the interior, so some vertex $v$ has both probabilities bounded below.

For clarity, let $d$ be the distance at $v$ to the absorbing set. Both probabilities are bounded below throughout the ball of radius $d/8$ at $v$ by the interior walk Harnack inequality. By reversal, expected visits there under the walks from $E$ are the sum of $p$ over the ball, up to the fixed degree factor six. This is at least $c d^2$. From first hitting the ball the expected visits before absorption are at most $C d^2$. For example, in each visit to the radius-$d/4$ ball, run until exiting radius $4d$ or absorption. The unrestricted exit time has mean $O(d^2)$ and there is a fixed chance of absorption first, by the connected wall running from distance $d$ to outside and the winding estimate around a nearest wall point, enlarging the outer constant if needed. The absorbing set is connected since each new query adjoins the old set. It extends far enough since $d\le 32l$ by the nearby old wall, and the original marks are outside radius $200l$ about $x$. Bounded $d$ uses a bounded path to absorption. Thus a positive mass reaches the small ball and a positive fraction is absorbed at black, as claimed. Optional stopping gives (P3). Interchanging the colors gives the other version.

## 3. Two ways to obtain a small factor

We record first the elementary upper estimate in the excursion argument. Suppose the walks counted by (P3) must leave $B(x,L)$ to hit black, $L\gg l$. Their mass is at most $C(l/L)^c$. Stop them at first exit and reverse their paths. Unrestricted walks launched along the incoming edges of this ball have total mass $O(1)$ reaching its half-radius before leaving again. Indeed expected visits to the whole ball summed over those edges are $O(L^2)$ by reversal, since each interior site contributes at most six. Starting in the half-radius ball there are at least $cL^2$ expected visits by the squared-distance martingale. From half-radius to $B(x,51l)$ before killing on the original wall costs an additional $C(l/L)^c$ by the inward estimate in [setting §3](setting.md), using a nearest old wall point. Reversal has no degree cost since the first and last edges are exchanged. This proves the estimate. Constant ratios can always be handled by enlarging constants in the final probability bounds.

Use a generic circle about $z$ of radius $\rho\ll D$, avoiding the lattice vertices, marks and tangencies, with $b$ outside. Suppose $z$ has a wall vertex at distance at most $2\rho$. We use the following two conditional bounds, with the original Euclidean separation $D=|z-w|$.

1. Let $C_z$ be the component containing $z$ inside the open circle in the current polygon. If there is a path from the current tip to $b$ avoiding $C_z$, with both marks outside $B(z,200A s)$, then for $s<d_z\le 2s\ll\rho$,
$$
             \Pr(T_z(s)<\infty)\le C(s/\rho)^c .                  \tag{P4}
$$
   Indeed all the local wall contacts of $C_z$ strictly inside the circle are of one color. An interior path in $C_z$ linking the two opposite arcs would cross the tip-to-target path. Apply (P3) with $x=z$ and the excursion bound with $L=\rho/2$.

2. Suppose the marks are joined by a path avoiding the component of $w$ in the polygon outside $\overline B(z,2\rho)$, the tip lies in $B(z,2\rho)$, and $b$ has distance at least $201 A s$ from $w$. Suppose also there is a wall vertex within $2\rho$ of $z$. With $x=w$, $d=d_w\le 2D$ and $s<d$, $s\le D/(10^5 A)$,
$$
       \Pr(T_w(s)<\infty)\le
             C\sqrt{s/d}\,(d/D)^c(\rho/D)^c .                     \tag{P5}
$$
   All wall contacts in that exterior component away from the circle have the same color. For $d>A s$ use (P2). To exit at the opposite color, walk from $w$ has to leave $B(w,D/4)$ and then enter $\overline B(z,2\rho)$ before killing. The outward estimate using the wall at $w$ and the inward estimate using the wall at $z$ give the two extra factors, with a trivial bound for the former if $d$ is comparable to $D$. For $d\le A s$, apply (P3). Excursions from $E$ must leave $B(w,D/4)$ and then reach $\overline B(z,2\rho)$. Their first cost is $C(s/D)^c$ as just proved, and their second at most $C(\rho/D)^c$ by the same inward estimate. This gives (P5).

All connections of boundary marks in this argument use paths with interiors in the polygon. To apply the color observation to walks one may shorten the region at issue by one lattice spacing, since steps have length one. The factors two and the margins in the estimates allow this.

## 4. A switch of records

Take $H=\min(m,D)/(10^6 A)$, with $m$ as in (P1). Use radii
$$
              r_i=H\,2^{-i},\quad i=0,\ldots,n,
              \qquad s_*\le r_n<2s_* .
$$
If $H<s_*$ the single-site bound of §1 already gives (P1), with a larger absolute constant. Otherwise order the records $T_x(r_i)$ of the two sites chronologically. We only count histories on which they are all finite, with both sites live as long as they still have records due. The records are strict by the distance estimate in §1 and the separation of the two sites. A run consists of consecutive records at one site, ending at a prescribed depth. If the run contains $j$ records, given the past just before the run (at the preceding run end), its probability is at most $C2^{-j/2}$. Indeed the current distance at this site exceeds the radius of its first pending record. Apply §1 directly to the last record. When the run begins with the very first record of the entire sequence, we have the stronger bound $C\sqrt{H/m}\,2^{-j/2}$.

Consider now a run ending at $z$ at depth $i$, followed by $j$ records at $w$, then at least one more run at $z$. We claim that **given the history at this run end at $z$**, the bound for the next two runs of lengths $j,k$ can be improved to
$$
                C\,2^{-(j+k)/2}\,2^{-c i}.                        \tag{P6}
$$
We can assume $i$ large enough for the scale separations below. Write $r=r_i$ and take $\rho$ generic in $(\sqrt{rH},2\sqrt{rH})$. The circle lies well away from the target since the initial marks have distance at least $m-O(1)$ from $z$. The tip now connects to $z$ inside the circle by §1. The distance at $z$ stays in $(r/2,r+1]$ until the next $z$ record, with upper bound $r$ once the pending query is performed.

At each state through the prescribed last record at $w$, let $C_z$ be as in §3. Track the condition
$$
             w\text{ connects to }b\text{ avoiding }C_z .
$$
If it holds at that last record at $w$, the tip connects to $w$ locally, hence to $b$ avoiding $C_z$. Apply (P4) to the next record at $z$ at radius $r/2$. This gives the extra factor $C(r/\rho)^c$. From that next record the rest of the run costs at most $C2^{-k/2}$ by §1, and reaching the last $w$ record cost at most $C2^{-j/2}$ as above.

Otherwise let $\sigma$ be the first failure of this condition from the run end at $z$ through the last $w$ record, stopping unsuccessfully if the prescribed live status or order is lost first. At $\sigma$ the tip lies in $B(z,2\rho)$ and it connects to $b$ avoiding the exterior component of $w$ used in (P5). Here are details.

* In case of immediate failure, the tip connects inside $C_z$ to $z$. Continue to $b$ by any polygonal path, keeping only the part after its last departure from $C_z$ and connecting to that departure through $C_z$. The tail avoids the exterior component of $w$ because any meeting with it would give the excluded connection. One can choose paths with finitely many circle crossings.
* In case of a change, take an old connecting path from $w$ to $b$ avoiding the old $C_z$, in general position at the triangle being removed. This general position choice is available because the portions of the circle in the polygon are finitely many disjoint smooth arcs, and a path touching the boundary of $C_z$ can be pushed slightly off it to the exterior side there. The path avoids the new $C_z$ too, since this component can only shrink. It must meet the triangle. The portions before first and after last contact remain in the retained component on their open parts, since $w,b$ are both retained. Their contact points can be joined just inside the retained polygon along the new side or two sides facing it. This short joining path must meet the new $C_z$, for otherwise the connection would persist. Thus the triangle and the new tip are within $2\rho$ of $z$. The tip can use the same side to join the final portion to $b$. That final portion avoids the exterior component of $w$ by the excluded connection. Contacts can be taken on open sides since these are interior paths in the old polygon. In the case of two new sides use a small interior detour at their common vertex.

Write $s$ for the last $w$ radius of the run, $s_0=2^{j-1}s$ its first radius. The switch is strictly before the last $w$ record as its tip is far from $w$. Partition the current distance $d_w$ at $\sigma$ into intervals $[v,2v)$ with $v=2^h s$, $h\ge0$. We have $s<d_w\le 2D$ by the wall near $z$. Reaching the interval costs at most $C\min(1,\sqrt{v/s_0})$ by §1, since if $2v<s_0$ it requires a fresh query within $2v$ of $w$. From $\sigma$ to the last $w$ record, (P5) gives at most
$$
            C\sqrt{s/v}\,(v/D)^c(\rho/D)^c .
$$
Summing the products costs $C 2^{-j/2}(\rho/D)^c$ since $\sum_{v\le 2D}(v/D)^c\le C$. Now use the ordinary bound for the final $z$ run. This proves (P6), decreasing $c$ as needed.

## 5. Summation

For a fixed word with $p$ runs let $i_j$ be the end depth of run $j$. Pay (P6) at odd $j\le p-2$, using the bound on runs $j+1,j+2$. These pairs are disjoint, and the remaining runs have the ordinary estimates. Do the same at even $j\le p-2$ instead. Taking the geometric mean of the two upper bounds yields
$$
      C^p\sqrt{H/m}\, 2^{-(n+1)}
                       \prod_{j=1}^{p-2}2^{-c i_j/2}.
$$
Indeed there are $2(n+1)$ records in all and the first run always pays the initial factor. The final two runs end at depth $n$. The word is determined by the starting site and the two sets of earlier end depths, strictly increasing for each site. Summing costs at most an extra constant by convergence of
$\prod_{i\ge0}(1+C2^{-c i/2})^2$.
Since $2^{-n}\asymp 1/H$ this is (P1).
