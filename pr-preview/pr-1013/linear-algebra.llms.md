# Linear Algebra

Code

Published

Last modified: 2026-12-10 01:22:04 (PST)

The linear algebra notes are split across these pages:

- The [Vectors](linear-algebra-vectors.llms.md) page: column vectors, transposes, linear combinations, special vectors, and orthogonality.
- The [Matrices](linear-algebra-matrices.llms.md) page: matrices, their [rows](linear-algebra-matrices.llms.md#def-matrix-row) and [columns](linear-algebra-matrices.llms.md#def-matrix-column), transposes, addition, and [scalar multiplication](linear-algebra-matrices.llms.md#def-scalar-mult).
- The [Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md) page: [matrix products](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult), [square matrices](linear-algebra-matrix-multiplication.llms.md#def-square-matrix), [identity matrices](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix), [matrix-vector products](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult), and the transpose rules for addition and multiplication.
- The [Linear and Affine Maps](linear-algebra-linear-maps.llms.md) page: linear and affine maps, and [hyperplanes](linear-algebra-linear-maps.llms.md#def-hyperplane).
- The [Subspaces and Rank](linear-algebra-subspaces.llms.md) page: rank, subspaces, [spans](linear-algebra-subspaces.llms.md#def-span), and linear dependence.
- The [Bases and Dimension](linear-algebra-bases.llms.md) page: bases, [coordinates](linear-algebra-bases.llms.md#def-coordinates), and dimension.
- The [Column Space and Null Space](linear-algebra-column-null-space.llms.md) page: column, row and null spaces of a matrix, and [Gram matrices](linear-algebra-column-null-space.llms.md#def-gram-matrix).
- The [Rank-Nullity and Rank Factorization](linear-algebra-rank-nullity.llms.md) page: [rank-nullity](linear-algebra-rank-nullity.llms.md#thm-rank-nullity), the rank of matrix products, and rank factorization.
- The [Affine Subspaces and Half-Spaces](linear-algebra-affine-subspaces.llms.md) page: affine subspaces, hyperplanes, and half-spaces.
- The [Sums and Direct Sums](linear-algebra-direct-sums.llms.md) page: sums and direct sums of subspaces.
- The [Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md) page: orthogonal complements and the fundamental theorem of linear algebra.
- The [Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md) page: inner products, the Cauchy-Schwarz inequality, the [triangle inequality](linear-algebra-inner-products.llms.md#thm-triangle-inequality), and the [norm](linear-algebra-inner-products.llms.md#def-norm) of a vector.
- The [Angles and Cosine Similarity](linear-algebra-angles.llms.md) page: the [angle between two vectors](linear-algebra-angles.llms.md#def-angle), cosine similarity, and Pearson correlation as the cosine similarity of centered vectors.
- The [Orthonormal Bases, Outer Products and Hilbert Spaces](linear-algebra-orthonormal-bases.llms.md) page: orthonormal bases, Gram-Schmidt, outer products, the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product), and Hilbert spaces.
- The [Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md) page: symmetric, diagonal, inverse, projection and orthogonal matrices, quadratic forms, the trace, and the [matrix inner product](linear-algebra-special-matrices.llms.md#def-matrix-inner-product).
- The [Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md) page: eigenvalues, the spectral theorem, [eigendecompositions](linear-algebra-decompositions.llms.md#def-eigendecomposition) and the SVD.
- The [Determinants](linear-algebra-determinants.llms.md) page: the [determinant](linear-algebra-determinants.llms.md#def-determinant) and its value for [diagonal matrices](linear-algebra-special-matrices.llms.md#def-diagonal-matrix), matrix products, and in terms of eigenvalues.
- The [Definite Matrices](linear-algebra-definite-matrices.llms.md) page: [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite) and semidefinite matrices, and [condition numbers](linear-algebra-definite-matrices.llms.md#def-condition-number).
- The [Matrix-Induced Inner Products and Mahalanobis Distance](linear-algebra-mahalanobis.llms.md) page: [matrix-induced inner products](linear-algebra-mahalanobis.llms.md#def-matrix-induced-inner-product), the [Mahalanobis distance](linear-algebra-mahalanobis.llms.md#def-mahalanobis), and $\mathbf{A}$-orthogonal vectors.
- The [Projections](linear-algebra-projections.llms.md) page: the [projection matrix onto a column space](linear-algebra-projections.llms.md#def-column-space-projector) and [orthogonal projection](linear-algebra-projections.llms.md#def-orthogonal-projection).
- The [Generalized Inverses and Linear Systems](linear-algebra-generalized-inverses.llms.md) page: generalized inverses, the [Moore-Penrose inverse](linear-algebra-generalized-inverses.llms.md#def-moore-penrose), and when a linear system has a solution.
- The [Solving Linear Systems and Least Squares](linear-algebra-least-squares.llms.md) page: back substitution, the QR factorization, the [LU factorization](linear-algebra-least-squares.llms.md#def-lu), least squares and the [normal equations](linear-algebra-least-squares.llms.md#def-normal-equations).
- The [Similarity and Diagonalization](linear-algebra-diagonalization.llms.md) page: [eigenspaces](linear-algebra-diagonalization.llms.md#def-eigenspace), [similar matrices](linear-algebra-diagonalization.llms.md#def-similar), and [diagonalizable matrices](linear-algebra-diagonalization.llms.md#def-diagonalizable).
- The [Schur Complements and the Cholesky Factorization](linear-algebra-cholesky.llms.md) page: Gram matrices, [block matrices](linear-algebra-cholesky.llms.md#def-block-matrix), [Schur complements](linear-algebra-cholesky.llms.md#def-schur-complement), and the [Cholesky factorization](linear-algebra-cholesky.llms.md#thm-cholesky).
- The [Complex Vectors and Matrices](linear-algebra-complex.llms.md) page: conjugate transposes and Hermitian matrices.

A link to a section, theorem or definition on this page from before the split goes on to the page that now holds it.

> **NOTE:**
>
> **Definition 1 (Matrix analysis)** **Matrix analysis** is the study of [matrices](linear-algebra-matrices.llms.md#def-matrix) and their algebraic properties, with operations on matrices, [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) of matrices and the [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) of matrices as example topics [\[1\]](#ref-wikipedia_matrix_analysis).

> **NOTE:**
>
> **Example 1 (Eigenvalues of a small matrix)** The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ has the [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) $3$ and $1$. Finding these eigenvalues is a question about $\mathbf{A}$ alone, so it is a topic of [matrix analysis](#def-matrix-analysis).

> **NOTE:**
>
> *Remark 1* (Linear algebra and matrix analysis). [Matrix analysis](#def-matrix-analysis) is usually placed within [linear algebra](linear-algebra.llms.md) and its applications [\[1\]](#ref-wikipedia_matrix_analysis), and these notes do not treat it as a separate subject: they use the name *linear algebra* for the material in the pages above. Banerjee and Roy [\[2\]](#ref-banerjee2014linear) pairs the two names in its title. Its preface says that its last two chapters cover [convergence](algebra-polynomials.llms.md#def-convergent-sequence) of [matrices](linear-algebra-matrices.llms.md#def-matrix) and [Hilbert spaces](linear-algebra-orthonormal-bases.llms.md#def-hilbert-space) [\[2, p. xvi\]](#ref-banerjee2014linear).

# 1 Further reading

- Strang [\[3\]](#ref-strang2023linear) is a widely used first course in linear algebra. It covers vectors, elimination, vector spaces, orthogonality, determinants, eigenvalues, and the singular value decomposition.
- Nield [\[4\]](#ref-nield2022essential) is a short, code-driven introduction to the linear algebra used in data science (Chapter 4).
- Axler [\[5\]](#ref-axler2024linear) is a proof-based treatment centered on vector spaces and linear maps. A free electronic version is available from the publisher.
- [The Linear Algebra Game](https://adam.math.hhu.de/g/zrtmrh/linearalgebragame) is a free browser game in which you prove linear algebra results in [Lean](https://lean-lang.org/), a programming language that checks proofs, with nothing to install. It follows Axler [\[5\]](#ref-axler2024linear) and works up to [inner products](linear-algebra-inner-products.llms.md#def-inner-product) and the [Cauchy-Schwarz inequality](linear-algebra-inner-products.llms.md#thm-cauchy-schwarz). It is optional.
- Lange [\[6\]](#ref-lange2010numerical) covers computing [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) and [eigenvectors](linear-algebra-decompositions.llms.md#def-eigenvector), including Jacobi’s method (Chapter 8), and the singular value decomposition, its properties, and its applications (Chapter 9).
- Fieller [\[7\]](#ref-fieller2018basics)
- Banerjee and Roy [\[2\]](#ref-banerjee2014linear)
- Searle and Khuri [\[8\]](#ref-searle2017matrix)
- Petersen and Pedersen [\[9\]](#ref-petersen2012matrix) is a free desk reference that collects matrix identities: it lists results on determinants, inverses, decompositions, and [derivatives](calculus-derivatives.llms.md#def-derivative) of vectors and matrices, so it is a quick place to look up a formula these pages prove.
- Stanford University [\[10\]](#ref-stanford2024ee278notes) (Stanford EE 278, taught by Tsachy Weissman) applies this page’s tools to probability and inference. Its “MMSE Geometry” lecture treats the best estimate as an orthogonal [projection](linear-algebra-projections.llms.md), and its lectures on spectral decomposition, the Karhunen-Loeve expansion and principal component analysis treat [diagonalization](linear-algebra-diagonalization.llms.md) of a covariance matrix.
- Peter Hammond’s lecture notes for a mathematics course for economics graduate students (<https://web.stanford.edu/~hammond/pjhLects.html>) include four parts on matrix algebra: [Part A](https://web.stanford.edu/~hammond/matrixAlgA20.pdf), [Part B](https://web.stanford.edu/~hammond/matrixAlgB20.pdf), [Part C](https://web.stanford.edu/~hammond/matrixAlgC20.pdf), and [Part D](https://web.stanford.edu/~hammond/matrixAlgD20.pdf).
- [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) is a 16-video YouTube playlist by Grant Sanderson (3Blue1Brown) that develops visual and geometric intuition for vectors, linear combinations, spans, linear transformations, matrix multiplication, determinants, inverses, dot and cross products, change of basis, and eigenvectors and eigenvalues.
- [MATH 204, Elementary Linear Algebra](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164342) at Western Washington University covers systems of linear equations, [matrices](linear-algebra-matrices.llms.md#def-matrix), linear independence, bases and [dimension](linear-algebra-bases.llms.md#def-dimension) in $\mathbb{R}^n$, [determinants](linear-algebra-determinants.llms.md#def-determinant), and [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue).
- [MATH 304, Linear Algebra](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164350) at Western Washington University covers [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors) bases, [linear maps](linear-algebra-linear-maps.llms.md#def-linear-map), [least squares](linear-algebra-least-squares.llms.md#def-least-squares), eigenvalues and eigenvectors, and abstract [vector spaces](linear-algebra-subspaces.llms.md#def-vector-space).
- [MATH 473, Numerical Linear Algebra](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=165294) at Western Washington University covers [norms](linear-algebra-inner-products.llms.md#def-norm), matrix factorizations, linear least squares, rounding error, conditioning and stability, and computing eigenvalues with the QR method.
- [MATH 504, Abstract Linear Algebra](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164382) at Western Washington University covers abstract vector spaces, linear maps, and spectral theory.
- [MATH 421, Metric Spaces](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164367) at Western Washington University studies [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) with a [metric](linear-algebra-vectors.llms.md#def-distance-metric), such as the distance from one vector to another, and covers [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) on metric spaces, compactness, and [continuity](calculus-integration.llms.md#def-continuous), with an emphasis on writing proofs.

# Definitions on this page

- [Definition 1 (Matrix analysis)](#def-matrix-analysis)

# References

\[1\]

Wikipedia contributors, “Matrix analysis — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Matrix_analysis>

\[2\]

S. Banerjee and A. Roy, *Linear algebra and matrix analysis for statistics*, vol. 181. Crc Press Boca Raton, 2014. Available: <https://www.routledge.com/Linear-Algebra-and-Matrix-Analysis-for-Statistics/Banerjee-Roy/p/book/9781420095388>

\[3\]

G. Strang, *Introduction to linear algebra*, 6th ed. Wellesley, MA: Wellesley-Cambridge Press, 2023. Available: <https://math.mit.edu/~gs/linearalgebra/>

\[4\]

T. Nield, *Essential math for data science: Take control of your data with fundamental linear algebra, probability, and statistics*. Sebastopol, CA: O’Reilly Media, 2022.

\[5\]

S. Axler, *Linear algebra done right*, 4th ed. in Undergraduate texts in mathematics. Springer, 2024. doi: [10.1007/978-3-031-41026-0](https://doi.org/10.1007/978-3-031-41026-0).

\[6\]

K. Lange, *Numerical analysis for statisticians*, 2nd ed. in Statistics and computing. Springer, 2010. doi: [10.1007/978-1-4419-5945-4](https://doi.org/10.1007/978-1-4419-5945-4).

\[7\]

N. Fieller, *Basics of matrix algebra for statistics with R*. Chapman and Hall/CRC, 2016. doi: [10.1201/9781315370200](https://doi.org/10.1201/9781315370200).

\[8\]

S. R. Searle and A. I. Khuri, *Matrix algebra useful for statistics*. John Wiley & Sons, 2017.

\[9\]

K. B. Petersen and M. S. Pedersen, “The matrix cookbook,” Technical University of Denmark, Nov. 2012. Available: <https://www2.imm.dtu.dk/pubdb/edoc/imm3274.pdf>

\[10\]

Stanford University, “EE 278, probability and statistical inference: Fall 2024 lecture notes.” Handwritten lecture notes, 2024. Available: <https://web.stanford.edu/class/ee278/lectures.html>

Back to top
