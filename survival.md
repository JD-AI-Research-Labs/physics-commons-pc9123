# Survival to a given scale

Use [the notation of the weight estimate](stages.md), and let $A_r$ be the event of reaching $T_r$ live. There is an absolute $K$ so that for all large enough $r$ and $S_0\ge Kr$,
$$
                 \Pr(A_r)\asymp \sqrt r\,W_0.                     \tag{H14}
$$
In particular survival for an additional logarithmic distance $t=\log(S_0/r)$ costs a factor comparable to $e^{-t/2}\sin(\pi h_0)$. For the law tilted by $W_r$ on $A_r$, normalized by $E W_r>0$, one has
$$
          \Pr^{W_r}(\min(h_{T_r},1-h_{T_r})\le u)\le C u .         \tag{H15}
$$

Indeed by (H5) the terminal radius on $A_r$ is $r(1+O(r^{-c}))$. Hence the bound $W_r\le C/\sqrt r$ and (H7) give the lower estimate. Conditional on $A_{Kr}$ and its stopping history, further survival down to $r$ entails a drop of the diagonal Green function of at least one, by (H4) with $K$ large enough. This costs at most $C h(1-h)$ at the earlier stop, by (H3). Integrate this inequality and use $h(1-h)\le C\sqrt{Kr}\, W_{Kr}$ on that event and (H7) once more. This gives the upper estimate. Restriction to $m\le u$ saves the factor $u$ in the trivial upper bound on $W_r$, proving (H15).

Write $H(D,z)$ for the probability of testing the marked cell. Uniformly for $S_0$ above an absolute constant,
$$
                          H(D,z)\asymp W_0.                       \tag{H16}
$$
For the upper bound, the explorer must reach a fixed large $r$ first. Indeed at the triangle where $z$ is newly tested the old boundary has neighbors of $z$, so the old conformal radius is at most four. Then use (H14).

For the lower bound choose the same $r$ fixed and large. By (H15), for a small absolute $\eta>0$ the histories at $T_r$ with $\eta\le h\le1-\eta$ account for at least half the expected weight. At each such history there are two lattice paths from $z$ to opposite colors in its present boundary, disjoint apart from $z$ and of uniformly bounded length. To see this, choose a fixed $M\gg r$ such that a walk from $z$ reaches distance $M-3$ before hitting the present boundary with probability less than $\eta/2$, using the outward estimate of [setting §3](setting.md) at a nearest wall point. Both colors are thus accessible in $B(z,M-3)$. In $B(z,M)$ no one interior vertex other than $z$ can disconnect $z$ from **all** boundary sites. Indeed use any of the paths in the smaller ball and if necessary detour round the deleted vertex on its triangular-lattice neighbor cycle, stopping at an earlier boundary hit if there is one. Join all reachable boundary sites of each color to its own terminal and both terminals to one sink. No single vertex except $z$ and the sink cuts this connection, since either color alone is accessible. Vertex Menger gives the assertion.

Require every future query on the interior vertices of either path except $z$ to take that path's color. Each such requirement costs at most a factor six by (H1). Their number is bounded by the number of sites in the fixed ball, so the probability is bounded below. Equivalently assign fresh uniforms to those sites in advance in intervals of length $1/6$ ensuring the two prescriptions. Until $z$ is tested it has access through uncolored sites to both colors by stopping each path on first encountering a colored vertex. Thus its harmonic value cannot freeze and it must be tested. The selected histories have probability at least $c\sqrt r\,W_0$ by (H7) and the upper bound on the weight, proving the lower estimate of (H16).
