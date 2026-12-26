# Returning near the start in the original half-plane chart

Use a [triangular explorer](setting.md) of mesh one and any conformal map $f:\mathbb H\to D$ taking $0$ to its starting mark and $\infty$ to its target. Set $L=|f'(\mathrm i)|$, and retain the **original** coordinates $w=\phi(x)=f^{-1}(x)$ throughout. Stop at the first time the actual traced strand reaches $\operatorname{Im}w=1$, completing the current triangle. Conditionally on the entire history to this stop,
$$
  \Pr\{\text{the remaining strand meets }|w|<\beta\}
                     \le C(\beta^c+L^{-c}),\qquad 0<\beta<1/8 .   \tag{U1}
$$
The constants are absolute. If the level is never reached there is no return event here. Completing the triangle adds no possible visit to this small disk when $L$ is large.

**Pre-hit convention.** The same conditional estimate holds if the first stop is immediately **before** the geometrically first contact of the next closed triangle with $\operatorname{Im}w=1$. At this stop its location is known from the history and its opposite vertex has not yet been queried in this step. Include the imminent step in the remaining strand. Both versions use (U1) with the history at their own stop.

This is a conditional version of the excursion argument of [Schramm and Sheffield, Propositions 6.3 and 6.5](https://arxiv.org/pdf/math/0310210#page=16). We use discrete boundary current and elementary energy estimates. In particular the radius in (U1) concerns a neighborhood of the original starting point in the chart, including locations arbitrarily near the real axis.

## 1. Geometry and energy comparison

All closed elementary triangles meeting $|w|\le 2$ have image diameter at most $\mu=C L^{-c_0}$ for some $c_0>0$, by the initial mesh estimate in [driver §1](driver.md). We also use for such a triangle $K$, with center $x_K$ and middle half $K'$ scaled about that center,
$$
   \operatorname{diam}\phi(K)\le C|\phi'(x_K)|,\qquad
   |\phi'(x)|\asymp |\phi'(x_K)|\quad(x\in K').                  \tag{U2}
$$
For clarity, the second claim and the first away from the original boundary follow by distortion. At a boundary vertex the domain in a small fixed disk is a sector of angle $j\pi/3$, $1\le j\le5$. Flatten by the power $3/j$ and use Schwarz reflection in the real axis. The result is univalent on a disk, since the reflected side and the original side have disjoint images. No pole is present there, as the target is an edge midpoint. In a smaller disk Koebe distortion bounds the oscillation by a constant times the derivative at a fixed interior point in the flattened chart. Take this point toward the triangle center, at a fixed positive distance from the vertex. Its derivative scale is comparable to $|\phi'(x_K)|$ by interior distortion along the segment to the center. The same argument on small half-disks covers straight portions of boundary sides. A side containing the target cannot be incident to a triangle meeting $|w|\le2$ by the mesh estimate. These fixed-size neighborhoods and the remaining interior part cover the triangle with boundedly many pieces, giving (U2).

Write $\widetilde h$ for continuous affine interpolation by triangles of a lattice function $h$ in a polygon made of the original triangles, also using $\widetilde h$ in $w$ coordinates. On each triangle the Dirichlet integral in the chart is comparable with the sum of squared edge differences, by conformal invariance and the equilateral shape. For a radial cutoff $\chi$ changing at scale $s\gg\mu$, with Lipschitz constant $C/s$ on its transition, each triangle there satisfies
$$
   \sum_{u,v\in K}(\chi_u-\chi_v)^2(h_u^2+h_v^2)
                  \le \frac C{s^2}\int_{\phi(K)}\widetilde h^2\,dA .  \tag{U3}
$$
In sums over a triangle use its vertices. Indeed bound the cutoff differences by (U2) divided by $s$ and integrate on $K'$ using (U2) and equivalence of norms on affine functions. In particular $\sum_{uv}(\chi_u-\chi_v)^2\le C$ for a fixed-ratio transition by using $h=1$ and disjoint triangle interiors. Constants here and below allow linear cutoffs with corners. All cutoffs are sampled at the sites.

## 2. Initial current at the stopped wall

Let $\Omega$ be the remaining polygon. Use the crossing of height one **before** completing its last triangle. The trace up to this crossing followed by the vertical ray to infinity in the initial chart is a simple crosscut of $D$. Except for the first contact, the ray above the hit misses the earlier trace by the definition of the stop. In $|w|<1/2$ each component of $\Omega$ has just one color on its old wall, meaning the part of its boundary coming from $\partial\Omega$. Indeed it lies on one side of this crosscut. Each vertex of the old wall there either is on the original boundary or was colored in a traversed triangle, where its side is prescribed by the incident strand. The latter triangle stays away from the added ray by the mesh estimate. Each vertex is joined inside that triangle to the corresponding side without crossing the strand. The same side convention holds along the whole explored path, by the alternating colors at each crossed edge. No claim is needed that the ray avoids all previously traversed triangles. The current two marks are outside the small disk.

For the pre-hit convention the same argument applies with a small change to the crosscut. Continue the traced portion from the current tip through the imminent triangle to the line, then toward infinity. To handle tangency or a contact at a lattice vertex, one may take this continuation in an arbitrarily small neighborhood of the triangle and the upward ray from the contact. No previously traversed triangle meets the line, and the earlier trace is compact and disjoint from the interior of the imminent triangle. In detail the contact point is interior to the original polygon because the image line lies in $\mathbb H$. Reach a point just inside the triangle near that contact, then cross the line in a small disk disjoint from the earlier trace. Retain a simple extension using the vertical ray above the line. All added pieces avoid $|w|<1/2$ by the initial mesh bound. Thus the sides at the old wall in the small disk are again determined by the actual previous trace. If there is no previous trace, such an initial triangle cannot meet the line for large $L$, since it contains the starting point.

Call the components with white wall the white components and write $h$ for discrete black harmonic measure in $\Omega$. We estimate the current from white wall vertices of $|w|\le s$,
$$
        I_0(s)=\sum_{\substack{v\in\partial\Omega\ {\rm white}\\|\phi(v)|\le s}}
                              \ \sum_{u\sim v}h_u
                           \ \le C s^{c_1},\qquad C\mu\le s\le c_2 .  \tag{U4}
$$
Here and throughout the graph consists of the edges of all closed triangles of $\Omega$, with all boundary vertices included. The analogous estimate for the opposite color holds by symmetry.

Here are details. Use $h$ on the white components in $|w|<1/2$ and zero on the others for this local calculation. In this disk the function is zero on the wall and harmonic at interior vertices away from the artificial outer circle by at least the mesh error. At a wall vertex each incident triangle within this disk is of its wall color. Put
$$
      E(s)=\int_{\phi(\Omega)\cap\{|w|<s\}} |\nabla\widetilde h|^2\,dA .
$$
For $s$ sufficiently larger than $\mu$, $4s<1/2$, take $\chi$ equal to one up to $2s$ and zero beyond $3s$. Summation by parts against $\chi^2 h$ gives
$$
 \sum_{uv}(\chi_u h_u-\chi_v h_v)^2
                  =\sum_{uv}h_u h_v(\chi_u-\chi_v)^2 .
$$
Edges are counted once. This follows by expanding the squares and using that the test is zero on the boundary. All products can be set to zero beyond the local region. The left side dominates $cE(s)$. By (U3) the right side is at most
$$
     \frac C{s^2}\int_{\phi(\Omega)\cap\{s<|w|<4s\}}\widetilde h^2\,dA
                        \le C(E(4s)-E(s)).
$$
The last inequality is the interval Poincaré inequality on each component of each semicircle in this annulus. Its endpoints are wall points with zero data, and its length is at most $4\pi s$. Equivalently use Cauchy–Schwarz along these arcs and integrate in radius. This proves a contraction $E(s)\le q E(4s)$ with $q<1$. At fixed small radii $E$ is bounded by the first estimate with $|h|\le1$. Iteration gives $E(s)\le C s^{c_3}$.

Now sum by parts against $\chi$ alone, with the same cutoff. The boundary sum with its sign reversed dominates $I_0(s)$ by nonnegativity. The edge pairing of $\nabla h$ and $\nabla\chi$ is bounded by $C\sqrt{E(4s)}$ by Cauchy–Schwarz, (U3) with the constant function, and the triangle energy comparison. This proves (U4).

## 3. Energy forced by a return

Work conditionally from $\Omega$. Set $r=\max\{2\beta,C_0\mu\}$ with a sufficiently large absolute $C_0$. Stop just **before** the first triangle meeting the open half-disk $|w|<r$. The next triangle is known before revealing its opposite vertex. Stop at termination if no such triangle occurs. A return in (U1) requires a hit in this test. Let $\sigma$ be this new stop and $h_\sigma$ the current harmonic function on the original vertices of $\Omega$. Include data on newly queried sites. Keep the determined monochrome value in any discarded pocket. Equivalently extend harmonically off the old wall and the newly queried sites. By [the harmonic martingale (H1)](setting.md), the sum $I_\sigma(s)$ given by the same formula as (U4) over the **fixed** white wall of $\Omega$ with $h_\sigma$ in place of $h$ is nonnegative and
$$
                               E I_\sigma(s)=I_0(s).
$$

Consider a hit in a white component $S$ of $\phi(\Omega)\cap\{|w|<1/2\}$. Close the traced portion since the first stop to a crosscut of $\Omega$. Continue through the interior of the imminent triangle into $|w|<r$ and then inside this half-disk to an old wall point there. This is possible since no previously used triangle of this portion meets the open half-disk. The component reached there has a wall point in it or on its relative boundary inside $|w|<r$, as is also seen by moving to the real line until first leaving the polygon. Take a simple extension, avoiding wall vertices at its end. The imminent triangle stays in $|w|<2r$ by the mesh bound. The extension meets the old wall in a white arc.

Let $U$ be the side of this crosscut incident to the black arc of the old wall. Within $3r<|w|<1/4$ every newly queried site on this side is black, by the same local triangle argument as in §2. Modify $h_\sigma$ to $g$ by setting it equal to one on the opposite side, retaining the old values on the $U$ side, including the wall there. In this annulus the crosscut avoids lattice vertices and crosses only edges with a black vertex on the $U$ side. Thus $g=1$ at both ends of any such crossing edge. In every traversed triangle here the modified affine function is identically one. These statements also hold for triangles contained with a mesh margin in the annulus. The argument does not require the extension to have any prescribed colors inside $2r$.

Choose a large absolute $M$ with $Mr$ small enough for (U4), leaving a fixed mesh margin. Take a cutoff $\chi$ supported in $4r<|w|<Mr$, equal to one for $8r\le |w|\le Mr/2$, with transitions at the two respective scales. Apply the same square identity to $p=1-g$ with test $\chi^2 p$. The only nonzero source terms come from the old white wall on the $U$ side. In detail, at interior vertices on that side with $p\ne0$, harmonicity holds and no incident edge crosses the strand, by the preceding crossing-edge observation. Newly queried vertices on this side have $p=0$. On a white wall vertex on this side $p=1$, and the sum of its drops to neighbors is $\sum_{u\sim v}h_\sigma(u)$ since again no incident edge can cross. Elsewhere the test vanishes. Hence
$$
          \sum_{uv}(\chi_u p_u-\chi_v p_v)^2
                    \le I_\sigma(Mr)+\sum_{uv}(\chi_u-\chi_v)^2
                    \le I_\sigma(Mr)+C .                         \tag{U5}
$$
The last constant is independent of $M$ by the two fixed-ratio cutoffs.

For almost every $t$ with $10r<t<Mr/3$, consider the semicircle $|w|=t$ in $S$. The traced portion has an odd number of crossings in $S$. Indeed its start is outside the disk and its end is inside in $S$. Excursions in other components have even counts. The crossings can be taken transverse and finite at almost every radius by piecewise analyticity, or by the one-dimensional area formula on the finitely many arcs. Each crossing has one incident subarc on the $U$ side. Since the total number is odd, at least one such subarc has its other endpoint on the old wall of $S$. Along it the interpolation of $\chi p$ goes from zero on the traversed triangle to one at the white wall. All parts of the adjacent triangles lie in the region of cutoff one. Cauchy–Schwarz along an arc of length at most $\pi t$ costs at least $1/(\pi t)$ in the integral of the squared tangential derivative. Integrate in $t$ and use the triangle energy comparison. The left side of (U5) is at least $c\log(M/30)$.

Fix $M$ large enough to force $I_\sigma(Mr)\ge1$ on this hit. Its probability is bounded by (U4) and the martingale equality. For a black component interchange colors. All the smallness conditions on $Mr$ are automatic when $\beta$ is small enough and $L$ large enough, and otherwise (U1) follows by increasing the constant. This proves (U1).
