# Finite transported time with no ordinary endpoint content

For the lattice convergence a boundary area hypothesis can be restricted to the **inside** of the domain. For Minkowski content defined by ordinary planar neighborhoods there is a difference. We construct a bounded Jordan domain and an ordinary inner triangular-grid approximation for which all of the following hold.

* The harmonic explorer converges from end to end with the conformally transported natural clock. Its normalized duration converges in all positive moments. The deterministic criterion (N10) holds.
* Almost surely that clock agrees with tube areas restricted to the inside of the domain on every arc.
* Almost surely on **every nontrivial initial arc** the ordinary $3/2$-dimensional Minkowski content in the plane does not exist. The lower content is the transported time and the upper content is strictly larger.

Thus failure can occur even with a finite, strictly advancing clock and no lost discrete time at the endpoint.

## 1. The inner area criterion

Keep the marked Jordan convergence assumption of [whole §1](whole.md). Write $a_\delta^+(t)$ for the area of points **in** the approximating polygon at distance at most $t$ from its boundary. Suppose
$$
          \lim_{s\downarrow0}\limsup_{\delta\downarrow0}
          \sum_{\substack{t\ {\rm dyadic}\\ \delta\le t\le 4s}}
                            a_\delta^+(8t)t^{-1/2}=0.             \tag{N12}
$$
Then the convergence and moment assertions of [whole §§1–2](whole.md) hold using conformally transported natural time with no endpoint atoms. Moreover on every subarc this time is almost surely the limit of ordinary rescaled tube areas **intersected with $D$**.

Indeed in [(L6)](cusp.md) count squares in each dyadic layer of distances $[t,2t]$ using a grid of side $t/4$. Every square meeting the layer lies in the polygon and inside the $8t$ boundary tube. Thus there are at most $16 a_\delta^+(8t)/t^2$ squares. Each costs $C_p t^{3/2}$ in normalized $L^p$ by [(M7)](moments.md). At the smallest scale $t\in[\delta,2\delta)$ count all lattice vertices up to distance $3t$ from the boundary, including the original wall vertices. Each belongs to at least one elementary triangle inside the polygon up to its edges. The triangles have disjoint interiors, area comparable to $t^2$, at most three counted vertices each and lie within the $8t$ tube. This proves the inner version of (L6), with the same mesh margin for [(L3)](length.md). The proof in whole §2 applies. In particular condition 1 of [the first moment criterion](criterion.md) follows as well.

Let $a^+(t)$ denote the corresponding inner area for $D$. Each interior point of $D$ belongs eventually to the approximating polygons, and the walls converge in Hausdorff distance. By Fatou as in (N8),
$$
              \sum_{0<t\le1,\ t\ {\rm dyadic}} a^+(4t)t^{-1/2}<\infty .
$$
The Whitney squares of side $l$ in [whole §3](whole.md) lie in the interior, so their number is at most $a^+(Cl)/l^2$. The random suprema in (N9) are again summable almost surely. For centers in $D$ with $l\le\epsilon$ use $a^+(C\epsilon)/\sqrt\epsilon=o(1)$. The same truncation of initial and terminal tails as in whole §3 gives the assertion simultaneously for all arcs. For compact interior arcs the full tube lies in $D$ for all sufficiently small radii. For later use, centers outside $D$ in the $\epsilon$-tube of any subarc lie within distance $\epsilon$ of $\partial D$. Hence along any sequence with two-sided wall area $a(\epsilon)=o(\sqrt\epsilon)$ the ordinary rescaled tube areas also converge to the transported time.

## 2. A thin winding band

As in [cusp §1](cusp.md) use coordinates $(x,y)$ for $x+e^{i\pi/3}y$. Put
$$
       r_j=2^{-j},\qquad h_j=r_j^4,\qquad
       w_j=r_j^6,\qquad m_j=r_j/h_j,\quad j=1,2,\ldots .
$$
Block $j$ occupies part of $[r_j,2r_j]\times[0,r_j]$. It winds when $j=k^2$ for an integer $k\ge2$. All other blocks are simply the bottom rectangle of height $w_j$ and width $r_j$.

In a winding block abbreviate the four parameters by $r,h,w,m$. Take the vertical columns
$$
            [r+ih,r+ih+w]\times[0,r],\qquad 0\le i<m .
$$
In the gap of width $h-w$ immediately following column $i$, take heights $[r-w,r]$ for $i$ even and $[0,w]$ for $i$ odd. This includes the last gap up to $2r$, which is at the bottom since $m$ is even. Take all rectangles closed. Form $D$ as the interior of their union with $a=(0,0)$ included, and use $b=(1,w_1/2)$.

The upper and lower boundaries are simple step arcs as in cusp §1. At each join just one side changes, including at the block seams where both neighboring end intervals start at height zero. The sides stay disjoint, tend to $a$ and close up by the right wall. Thus $D$ is Jordan. In mesh $\delta_n=w_n$ for $n\ge3$ take the component of the ordinary inner approximation containing a fixed point in the first block, using the triangle convention of cusp §1. It is exactly the interior of the first $n$ blocks taken together. All their sides are grid aligned. The first mesh column just to the left of $r_n$ is contained in the horizontal extent of the final bottom strip of block $n+1$, since $h_{n+1}-w_{n+1}>\delta_n$. The strip height $w_{n+1}=\delta_n/64$ excludes every elementary triangle spanning that column. Mark the lowest edge midpoint of the left closing wall and a closest edge midpoint to $b$ on the right wall. The approximations converge as marked Jordan curves, since the entire part replaced by the closing wall has diameter $O(r_n)$. Hence the marked inverse charts converge as in whole §1.

For each block write $P_j$ for the sum of perimeters of its rectangles. Then
$$
         P_j\le C r_j^{-2},\qquad
         |{\rm block}\ j|\le C P_j w_j .
$$
Indeed in a winding block there are $m_j$ vertical passages of length $r_j$ and $m_j$ gaps of length at most $h_j$. In a nonwinding block $P_j\le C r_j$. For any rectangle its points near the polygon wall lie near its own boundary as well. Thus uniformly in $n$ and for $0<t\le1$,
$$
     a_{\delta_n}^+(t)
           \le C\sum_{j\ge1} r_j^{-2}\min(t,r_j^6)
           \le C' t^{2/3}.                                       \tag{N13}
$$
Use the perimeter bound times $t$ or the whole area and split the geometric sums at $r_j=t^{1/6}$. This proves (N12).

## 3. Two subsequences of ordinary tube areas

For the limit boundary, a useful upper bound on the two-sided area for any $l\ge1$ is
$$
           a(t)\le C\left[t\sum_{j\le l}P_j+t^2+r_{l+1}^2\right].
$$
Indeed the boundary pieces through block $l$ belong to a closed rectifiable polygon of length at most $\sum_{j\le l}P_j$. Cover by balls at spacing $t$ in arclength. The entire tail is within $C r_{l+1}$ of the start. In particular $a(t)\le C\sqrt t$ by taking $r_l\asymp t^{1/4}$ for small $t$. The same upper bound holds uniformly on the approximations, truncating the sum and covering the closing wall too.

Now let $j=k^2$, $j'=(k+1)^2$ and take $l=j'-1$. Since all blocks strictly between $j$ and $j'$ are nonwinding, $\sum_{i\le l}P_i\le C r_j^{-2}$. With
$$
                         t_k=r_j^2 r_{j'}^2
$$
the bound gives $a(t_k)/\sqrt{t_k}\to0$ since $r_{j'}/r_j\to0$. By §1 the ordinary rescaled tube areas along this subsequence converge to the transported time. They can never have a smaller lower limit, by restriction to $D$.

For the second subsequence take $\epsilon_k=h_j/100$ for the winding blocks $j=k^2$. Every continuous initial arc in $\overline D$ starting from $a$ and reaching a positive $x$ coordinate must traverse all these blocks for large $k$. Between the midlines of successive gaps the arc must pass from the top to the bottom height range or vice versa. Take the section from the last hit of the earlier midline before the first hit of the next to that next hit. At every height from $r_j/3$ to $2r_j/3$ the section must visit the intervening vertical column. Choose points there at heights separated by $10\epsilon_k$ for all $m_j-1$ such columns. Their full Euclidean $\epsilon_k$-balls are pairwise disjoint, by the column spacing and the lower singular value $1/\sqrt 2$ of the coordinate map. Their union has area at least
$$
                    c\,m_j r_j\epsilon_k \ge c' r_j^2 .
$$
This union lies in the block rectangle, and the entire domain within that rectangle has area at most $C r_j^{-2}w_j=C r_j^4$. Thus **outside** $D$ alone we have at least $c''\sqrt{\epsilon_k}$ of tube area. This also shows that the upper Minkowski dimension of the wall is exactly $3/2$.

The limiting SLE has continuous initial arcs reaching positive $x$ at every positive time, almost surely. Adding the strict positive lower bound from outside to the convergent inner tube contribution proves the claimed nonexistence of ordinary content. The argument applies simultaneously to all these arcs on the event of §1.
