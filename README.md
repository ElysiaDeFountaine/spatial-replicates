# The cost of adaptation for a spatial slope with replicated measurements

[Read the preprint (PDF)](./spatial-replicates.pdf) · [Download the LaTeX source](./spatial-replicates-latex.zip) · [Browse the source](./source/)

**Preprint · 31 December 2026 · 48 pages**  
This manuscript has not undergone external peer review.

How much longer must a confidence interval be when the smoothness and radius of an exposure trend are unknown? The paper studies a fixed spatial design with independent Gaussian observations across sites. Instruments at the same site can have correlated errors. Their error covariance depends on one of $K$ known groups.

Every interval must attain the stipulated coverage over the full model. For each trend class we compare the expected length of a single adaptive interval with the best worst-case expected length achievable by an interval designed for that class. Length is evaluated at a common reference law for the covariance parameters, with unit slope and zero response trend.

## Main result

Theorem 2.1 gives the following order for the worst-design ratio over $n$ sites, with comparison constants independent of $K$.

$$
\mathfrak R_{n,K}\asymp (1+\log\log(en))^{(1-2^{-R})/2},
\qquad R=\lfloor (K-1)/2\rfloor,\qquad 1\le K\le n.
$$

The exponent is zero for one or two groups, $1/4$ for three or four, and $3/8$ for five or six. The uniform comparison also covers slowly growing numbers of groups.

The matching bounds assume a fixed positive signal scale, at least two available instruments and baseline Hölder exponent $0<a<\min(1,D/4)$ in dimension $D$. The design family allows irregular layouts, partial replication and equality constraints on primary error variances across groups. The lower bound uses particular designs in that family. The upper bound also covers a known signal scale that tends to zero.

## Reading guide

| Pages | Topic |
| --- | --- |
| 2–5 | Related work, model, length comparison and main theorem |
| 5–16 | The benchmark on a fixed design and its realization by bounded random trends |
| 16–30 | Allocation across groups, local tests and tests on three labels |
| 30–37 | Combining the test bounds into one feasible matrix pair |
| 37–45 | A layered design and a mixture giving the lower bound |
| 45–46 | Interpretation, failure of a fixed contrast coefficient and open extensions |
| 47–48 | References |

## Rebuilding the paper

The [entry point](./source/main.tex) uses pdfLaTeX with standard LaTeX packages, Latin Modern and TikZ. See the [build instructions](./source/BUILD.md). The diagram and bibliography are included in the source.
