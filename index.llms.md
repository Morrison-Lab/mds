# Math for Data Science

Code

Published

Last modified: 2026-12-10 14:54:46 (PST)

# Welcome

> Math is not just a way of calculating numerical answers; it is a way of thinking, using clear definitions for concepts and rigorous logic to organize our thoughts and back up our assertions.

Cheng [\[1\]](#ref-cheng2025math)

These notes collect the mathematics that data science courses assume: mathematical notation, algebra (including exponentials and logarithms), univariate calculus, linear algebra, vector calculus, optimization, and proof writing. Some key results are listed here, organized by topic.

The first six topics are the foundations. Apart from a few remarks in Algebra that touch on calculus, they assume no calculus, so a course on discrete math, such as [Math for Computer Science](https://morrison-lab.github.io/mcs/), can build on them directly:

- [Notation](notation.llms.md): common symbols
- [Number Systems](https://morrison-lab.github.io/mcs/number-systems.html): the integers, natural numbers, even and odd numbers, and the [rational](https://morrison-lab.github.io/mcs/chapters/contrapositive-contradiction.html#def-rational-numbers), [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers), and [irrational numbers](https://morrison-lab.github.io/mcs/chapters/contrapositive-contradiction.html#def-irrational-numbers). [Probability](https://morrison-lab.github.io/pds/probability-basics.html#def-probability) and statistics count with the integers and natural numbers, and [measure](measures-measure-spaces.llms.md#def-measure) sizes and probabilities with the [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers).
- [Sets and Functions](sets-functions.llms.md), on four pages:
  - [Sets](https://morrison-lab.github.io/mcs/sets.html): sets, subsets and supersets, the empty set, unions, intersections, and set differences, and the extended non-negative real numbers. Probability describes [events](measures-measure-spaces.llms.md#def-event) as sets of [outcomes](measures-measure-spaces.llms.md#def-outcome).
  - [Functions](https://morrison-lab.github.io/mcs/functions.html): functions with their [domains](https://morrison-lab.github.io/mcs/chapters/relations.html#def-domain), [codomains](https://morrison-lab.github.io/mcs/chapters/relations.html#def-codomain), and [images](https://morrison-lab.github.io/mcs/chapters/relations.html#def-image), [sequences](https://morrison-lab.github.io/mcs/chapters/induction.html#def-sequence), and [countable sets](https://morrison-lab.github.io/mcs/chapters/sets.html#def-countable-set). [Random variables](https://morrison-lab.github.io/pds/random-variables.html#def-random-variable), [densities](https://morrison-lab.github.io/pds/random-variables.html#def-density-measure), and measures are functions.
  - [Expressions and Algorithms](https://morrison-lab.github.io/mcs/expressions-algorithms.html): expressions, parse trees, and algorithms
  - [Indicator Functions](indicator-functions.llms.md): set and predicate indicators, the Iverson bracket, the Kronecker delta, and their algebraic properties
- [Algebra](algebra.llms.md): equalities and [inequalities](https://morrison-lab.github.io/mcs/proof-writing.html#def-inequality), [infimum](algebra-convexity.llms.md#def-infimum) and [supremum](algebra-convexity.llms.md#def-supremum), percent, sums, products, quotients, limits of sums, notational shorthands, exponentials and logarithms
- [Proof Writing](https://morrison-lab.github.io/mcs/proof-writing.html): propositions, quantifiers, proofs and [derivations](https://morrison-lab.github.io/mcs/proof-writing.html#def-derivation), and showing and annotating every step of a [derivation](https://morrison-lab.github.io/mcs/proof-writing.html#def-derivation)
- [Induction and Recursion](https://morrison-lab.github.io/mcs/induction.html) in the Math for Computer Science notes: [recursively defined sequences](https://morrison-lab.github.io/mcs/induction.html#def-recursive-sequence) and [strong induction](https://morrison-lab.github.io/mcs/induction.html#def-strong-induction)

The remaining topics build on the foundations and on each other:

- [Measures](measures.llms.md): $\sigma$-algebras, [finite](https://morrison-lab.github.io/mcs/functions.html#def-finite-set) and [countable additivity](measures-additivity.llms.md#def-countable-additivity), measures, and the counting measure
- [Calculus](calculus.llms.md): [derivative](calculus-derivatives.llms.md#def-derivative) rules, [Taylor series](calculus-taylor-series.llms.md#def-taylor-series), [antiderivatives](calculus-integration.llms.md#def-antiderivative), regularity conditions (the [continuity](calculus-integration.llms.md#def-continuous), [differentiability](calculus-derivatives.llms.md#def-differentiable), and [integrability](calculus-integration.llms.md#def-integrable) that results assume), the Fundamental Theorem of Calculus, and double integrals
- [Linear Algebra](https://morrison-lab.github.io/lads/linear-algebra.html): vectors, matrices and their operations, special matrices, quadratic forms, eigendecompositions, definite matrices, determinants, and the design matrix
- [Vector Calculus](https://morrison-lab.github.io/vcods/vector-calculus.html): derivatives with respect to vectors and matrices, quadratic forms, and the vector chain rule
- [Optimization](https://morrison-lab.github.io/vcods/optimization.html): optimality conditions, Taylor approximations, convexity in several variables, Lagrange multipliers, Newton’s method, and gradient descent

# Further reading

These resources cover related material.

- [Mathematical Methods in Data Science (MMiDS)](https://mmids-textbook.github.io/index.html) by Sebastien Roch (University of Wisconsin-Madison), is available online and in print from Cambridge University Press. It grew out of MATH 535, a one-semester advanced undergraduate and master’s course at the University of Wisconsin-Madison. It is written as an invitation to data science and AI for math students, and as a mathematical companion to machine learning, AI, and statistics courses. Its chapters treat least squares, optimization (finding where a function is smallest or largest), the singular value decomposition, spectral graph theory, probabilistic models, random walks on graphs, and neural networks, so they overlap with our linear algebra and vector calculus pages.

- [UCLA Biostat 216, Mathematical Methods for Biostatistics](https://github.com/ucla-biostat-216) is a course for first-year biostatistics MS and PhD students at UCLA. As of October 2026, the most recent course site in the organization is the [2024 Fall edition](https://ucla-biostat-216.github.io/2024fall/), taught by Hua Zhou. Its [schedule](https://ucla-biostat-216.github.io/2024fall/schedule/schedule.html) links slides on vectors, matrices, vector spaces, rank, orthogonal projection, matrix inverses, least squares, determinants, eigendecompositions, positive (semi)definite matrices, the SVD, and multivariate calculus and optimization. Those topics overlap with our [linear algebra](https://morrison-lab.github.io/lads/linear-algebra.html) and [vector calculus](https://morrison-lab.github.io/vcods/vector-calculus.html) pages.

- [Calculus for Machine Learning](https://www.youtube.com/playlist?list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx) is a YouTube playlist by Jon Krohn (56 videos as of October 2026), taken from his Machine Learning Foundations series. It includes limits, derivative rules, partial derivatives, and integrals, so it overlaps with our [calculus](calculus.llms.md) and [vector calculus](https://morrison-lab.github.io/vcods/vector-calculus.html) pages. Those pages link the individual videos in the sections they match.

- [3Blue1Brown playlists](https://www.youtube.com/@3blue1brown/playlists) by Grant Sanderson produce animated visual explanations of core mathematical concepts. Recommended playlists include:

  - [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) covers vectors, linear combinations, linear transformations, matrix multiplication, determinants, inverse matrices, dot and cross products, change of basis, and eigenvectors and eigenvalues, overlapping with our [linear algebra](https://morrison-lab.github.io/lads/linear-algebra.html) page.
  - [Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) covers limits, derivatives, product and chain rules, implicit differentiation, integration, and Taylor series, overlapping with our [calculus](calculus.llms.md) page.
  - [Neural Networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) covers gradient descent and backpropagation calculus, visualizing multivariable optimization in connection with our [vector calculus](https://morrison-lab.github.io/vcods/vector-calculus.html) and [optimization](https://morrison-lab.github.io/vcods/optimization.html) pages.

# Using these notes in another site

Course sites link to these pages by URL; they do not include this repository as a git submodule. A host site that keeps a copy of this repository at its root, named `mds`, can still include fragments with paths that start with `mds/`, for example `{{< include mds/_notation.qmd >}}`. This site includes its own fragments the same way, through a `mds` symlink that points at the repository root.

Each page’s content is in one or more fragments, which a host page can include, even where this site’s own page only lists its sub-pages:

| Page | Fragment(s) to include |
|----|----|
| [Notation](notation.llms.md) | `mds/_notation.qmd` |
| [Indicator Functions](indicator-functions.llms.md) | `mds/_indicator-functions.qmd` |
| [Algebra](algebra.llms.md) | `mds/_algebra.qmd` |
| [Measures](measures.llms.md) | `mds/_measures.qmd` |
| [Calculus](calculus.llms.md) | `mds/_subfiles/derivatives/_sec-*.qmd`, `mds/_subfiles/derivatives/_sec-taylor-*.qmd`, `mds/_calc-integrals.qmd`, and the double-integral subfiles `mds/_subfiles/calculus/_*fubini*.qmd` |
| [Vector Calculus](vector-calculus.llms.md) | `mds/_subfiles/vector-calc/_sec_vector_calc.qmd` |
| [Optimization](optimization.llms.md) | `mds/_subfiles/optimization/_sec_optimization.qmd` |

`_notation.qmd`, `_indicator-functions.qmd`, `_algebra.qmd`, and `_measures.qmd` include `latex-macros/macros.qmd` themselves; a host page that includes any of the other fragments must include `latex-macros/macros.qmd` first, as the pages of this site do.

Quarto resolves `@id` cross-references only within one rendered page, so a host site that links to a result here uses an explicit link, `[text](notation.qmd#id)`.

# References

\[1\]

E. Cheng, “Opinion \| how math turned me from a D.E.I. Skeptic to a supporter,” *The New York Times*, 2025, Accessed: Sep. 05, 2025. \[Online\]. Available: <https://www.nytimes.com/2025/09/05/opinion/math-dei.html>

Back to top
