# The cost of adaptation for a spatial slope with replicated measurements

[Read the preprint (PDF)](./spatial-replicates.pdf) · [Download the LaTeX source](./spatial-replicates-latex.zip) · [Browse the source](./source/)

**Preprint · 31 December 2026 · 49 pages**

**AI use.** OpenAI ChatGPT and Codex generated substantial parts of the proposed proof of Theorem 2.1. The preprint has not undergone external peer review. [Read the full disclosure below](#statement-on-ai-use) or see [page 47 of the paper](./spatial-replicates.pdf#page=47).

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
| 47 | Statement on AI use |
| 48–49 | References |

## Statement on AI use

OpenAI ChatGPT and Codex participated in the research, including the development of the argument for an upper bound with constants independent of $K$. This account covers the work leading to the English preprint. The available records do not identify the model version for every step.

**Starting materials and human direction.** The researcher supplied earlier manuscripts and supporting files, directed the investigation of the gap for slowly growing $K$, and requested counterexample searches and separate checks. The earlier materials already contained the model, a benchmark for each design, the exponent for fixed $K$, a coarser upper bound uniform in $K$ and a weighted, layered lower bound. This account cannot fully separate human and AI contributions to those earlier materials.

### Mathematical work

| Part of the paper | Work performed by AI agents |
| --- | --- |
| Sections 3–4, fixed-design benchmark | Examined and reconstructed earlier arguments for the second-moment optimization, the realization of bounded random trends and the comparison of mixtures. |
| Section 5, scales | Developed the segmentation of variance shifts, the nonlinear transformation within each segment and the recursion that accounts for the cost of the last segment. |
| Section 6, tests | Derived a test on three labels with a single witness across prefixes for a given triple, rescaled the outer contrast and made the eligibility condition for the terminal test explicit. |
| Section 7, reconstruction | Combined the anchor and active-center arguments, derived the weighted sum of errors across segments and the reciprocal bound on contributions from higher groups, and examined positive semidefiniteness after clipping. |
| Section 8, layered lower bound | Reconstructed the earlier design and checked the site counts, class-specific denominators, support of the priors, mixture comparisons and refinement to exactly $K$ groups. |

**Counterexamples and numerical work.** Before the new upper-bound argument was complete, a separate AI investigation found failures in proposed extensions of earlier methods. Treating groups separately could spend the same matrix constraint repeatedly. An unscaled contrast at $K=5$ gave a normalized gain of $-3.11$. Section 9 discusses these problems. AI agents later examined how the revised construction handles them. They wrote and ran Python code for finite examples, algebraic checks and simulations of selected tests, and R code to cross-check selected calculations. These checks do not prove the theorem or establish uniform coverage. The accompanying ZIP contains the paper's LaTeX source. The research scripts are outside this repository.

**Literature and manuscript.** AI tools searched for related papers, compared their assumptions and rates, assembled the bibliography, drafted and revised the English manuscript, and produced the LaTeX source and Figure 1. The search cannot establish priority.

**Status of review.** Separate AI agents examined parts of the arguments and proposed corrections. This was an internal AI review. The manuscript has not undergone external peer review or formal proof verification. No claim is made that a human has independently verified every argument and citation.

## Rebuilding the paper

The [entry point](./source/main.tex) uses pdfLaTeX with standard LaTeX packages, Latin Modern and TikZ. See the [build instructions](./source/BUILD.md). The diagram and bibliography are included in the source.
