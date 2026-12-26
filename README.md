# The harmonic explorer at a cell and in natural time

Proposed proof for [Physics Commons PC-9123](https://openrsi.foundation/openrsi-physics/commons/p/PC-009123/), following the questions in [Du, Gao, Li and Zhuang, p. 6, item 4](https://arxiv.org/pdf/2205.15901#page=6). This is a mathematical manuscript for expert review. It includes a boundary qualification and counterexamples for the second question.

## Results

Use the [Schramm–Sheffield exploration](setting.md) in triangular-lattice Jordan polygons. The mesh $\delta$ is the distance between adjacent hexagon centers. Let $F:D\to\mathbb H$ send the start to zero and the target to infinity, and $G_D$ denote the Euclidean Green function of chordal $\mathrm{SLE}_4$ in the [Lawler–Rezaei convention](https://arxiv.org/pdf/1211.4146#page=3).

* **One point.** Under marked kernel convergence, for any cells centered at $z_\delta\to z\in D$,
$$
  \lim_{\delta\downarrow0}\delta^{-1/2}
      \Pr(\text{the explorer follows an edge of the cell at }z_\delta)
   =c_I\operatorname{crad}_D(z)^{-1/2}\sin(\arg F(z))
   =\frac{c_I}{\sqrt2\,a_4}G_D(z).
$$
Here $0<c_I<\infty$ is a lattice constant and $a_4=G_{\mathbb H}(i)$. In fact [the uniform version (G1)](profile.md) uses the **discrete** harmonic measure instead of the conformal angle and has relative error tending to zero even with no angle cutoff. We improve this in [the rate theorem (G3)](rate.md) to $O(S^{-\alpha})$ for some $\alpha>0$, with $S$ the conformal radius in lattice units. It also holds with a second constant $c_L$ for the expected half-count of incident edges crossed.
* **Several points.** For any fixed number of distinct limiting interior points, the ordered query probabilities divided by $\delta^{n/2}$ converge to the ordered Euclidean SLE Green functions times $(c_I/(\sqrt2\,a_4))^n$. We also obtain [mixed local moments](marked.md) and convergence under conditioning at one cell to the two-sided radial law stopped at that point. No assertion is made for colliding limits.
* **Interior time.** Under the same convergence, the step measures multiplied by $\delta^{3/2}/k_L$, jointly with the path, converge on compact interior tests to the natural measure with its capacity times. The exact conversion is $k_L=2c_L/(\sqrt3\sqrt2\,a_4)$. See [the interior theorem](interior.md).
* **End to end.** In bounded domains with marked uniform Jordan convergence and [the boundary tube condition (N6)](whole.md), give each step duration $\delta^{3/2}/k_L$. The full paths converge in law uniformly, held fixed after termination, to $\mathrm{SLE}_4$ timed by ordinary $3/2$-dimensional Minkowski content. The durations converge jointly and in all positive moments. The fraction of steps that make no new color query tends in probability to $1-c_I/c_L$, strictly between zero and one half. A sufficient condition for (N6) is a uniform boundary tube area bound $Ct^{2-b}$ above the mesh for some $b<3/2$. This includes mesh-accurate approximations to rectifiable Jordan boundaries.
* **Sharpness of the qualification.** Even for marked inner Jordan approximations with the power bound at $b=3/2$, the rescaled duration to leave a shrinking neighborhood of the start can tend to infinity in probability. In another example the divergence holds for every trajectory. See [the narrowing passages](cusp.md). Thus a general claim for arbitrary simply connected domains with a finite clock starting at the marked end is false. For the conformally transported natural clock there is also an [exact criterion for joint convergence with convergence of means](criterion.md) using only the starting polygon. In [a further example](short-tube.md) the paths converge with that clock in finite time with all positive moments, yet ordinary planar Minkowski content fails to exist on every nontrivial initial arc. The corresponding area measured inside the domain does converge.

A step is a traversed triangle, including deterministic turns. The two terminal half edges together count as one. Defining the hexagon mesh by its side length instead rescales the constants. We do not compute the numerical lattice constants or give an explicit exponent. For domains that approximate the limit at an unspecified rate, the error in replacing the discrete profile by the limiting one may also depend on this approximation.

## How to check the proof

Start with [the extremal argument](profile.md). The principal difficulty is turning approximate agreement of conformal charts into agreement of the physical lattice paths at the **same cell**. The following order separates that issue from the Green weight and the clock.

1. [Cell test and potential estimates](setting.md), [radial steps](stages.md) and [survival](survival.md) give an almost preserved positive weight with summable relative errors. [Steps versus queries](length.md) gives the second local mark and the strict comparison.
2. [Chordal comparison](driver.md) supplies a quantitative driver estimate directly in the current polygon. [Weighted radial descent](radial.md) couples angles and normalized inverse maps at a common scale. This stage uses a changed probability measure.
3. Return to ordinary conditional laws. [Reverse flow](reverse.md) and [alignment](align.md) arrange a much closer match at a smaller scale. [Real driver gaps](corridor.md) and [return probabilities](return.md) control visits to the old wall. [The energy identity](energy.md) bounds the discrepancy of the two sequences of coin probabilities along a common path.
4. [Joining](join.md) and [the base case and retries](retry.md) give identical continuations with probability bounded below. [The last approach](mouth.md) localizes the test, including visits after the first query. [Profile §4](profile.md) compares log likelihoods even on a rare visit and identifies the two extrema.
5. [Two sites](pair.md) gives a pointwise upper bound. [Second moments](squares.md) and [higher moments](moments.md) control counts by another argument using the discrete Green function. [Interior identification](interior.md) uses conditional first moments in the limiting filtration. [The full clock](whole.md), [criterion](criterion.md) and [examples](cusp.md) treat the boundary.

6. [Switching among several sites](switches.md) controls visits with interleaved orders. [Long detours](far.md) and [the rooted limit](rooted.md) justify conditioning on one query. [Ordered Green functions](multipoint.md) then follow by induction. [Late crossings](late.md) justify the extension to incident-edge marks. This section is independent of the full-clock and boundary arguments.

7. For the power error, [matching a derivative in addition to the value](fixed.md) makes the required starting precision independent of the mesh. [Comparison in a common disk](patch.md) pays for a loss of agreement according to the depth of the visit. [The oscillation estimate](rate.md) combines the two.

There is no simulation or machine milestone to run. The arguments and source checks are recorded in the [work log](log.md).

## Attribution

Jacob Damböck initiated the project and authorized autonomous research. OpenAI Codex (GPT-6) and collaborating agents performed the research, derivation, writing and checks. Original material is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked works retain their licenses.
