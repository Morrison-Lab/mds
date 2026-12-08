# Definite Matrices

Code

Published

Last modified: 2026-12-08 12:15:42 (PST)

# 1 Definite Matrices

> **NOTE:**
>
> **Definition 1 (Positive semidefinite matrix)** A $p \times p$ [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) $\mathbf{A}$ is **positive semidefinite** [\[1\]](#ref-wikipedia_definite_matrix) if it satisfies both conditions:
>
> - $\mathbf{A}$ is symmetric ([Definition 3 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-symmetric-matrix)).
> - Every quadratic form ([Definition 13 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-quadratic-form)) in $\mathbf{A}$ is non-negative: ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \ge 0$ for every vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ of length $p$.

> **NOTE:**
>
> **Example 1 (A positive semidefinite matrix)** Let $\mathbf{B} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, which is symmetric. For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, x_2)$:
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{B} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= x_1^2 + x_1 x_2 + x_2 x_1 + x_2^2
> && \text{(multiply out the quadratic form)}
> \\
> &= (x_1 + x_2)^2
> && \text{(complete the square)}
> \\
> &\ge 0
> && \text{(a square is non-negative)}
> \end{aligned}$$
>
> So $\mathbf{B}$ is positive semidefinite.

> **NOTE:**
>
> **Theorem 1 (Entries and symmetry of a Gram matrix)** Let $\mathbf{A}$ be an $m \times n$ matrix with columns $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_n$, and let $\mathbf{G} = {\mathbf{A}}^{\top} \mathbf{A}$ ([Definition 6 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#def-gram-matrix)).
>
> 1.  Entry $(i, j)$ of $\mathbf{G}$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_i \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j$.
> 2.  $\mathbf{G}$ is symmetric ([Definition 3 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-symmetric-matrix)).
> 3.  ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{G} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = \mathopen{}\left\lVert\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 \ge 0$ for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^n$, so $\mathbf{G}$ is positive semidefinite ([Definition 1](#def-positive-semidefinite)).

> **NOTE:**
>
> *Proof*. **Entries.** Row $i$ of ${\mathbf{A}}^{\top}$ is ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_i}^{\top}$, so entry $(i, j)$ of ${\mathbf{A}}^{\top} \mathbf{A}$ is the dot product of that row with column $j$ of $\mathbf{A}$, namely ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_i}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_i \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j$.
>
> **Symmetry.** The dot product is commutative, so
>
> $$\begin{aligned}
> g_{ij} &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_i \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_i \\
> &= g_{ji}.
> \end{aligned}$$
>
> **Positive semidefiniteness.** For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$,
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{G} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\,{\mathbf{A}}^{\top}\,\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(substitute } \mathbf{G} \text{)}
> \\
> &= {(\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})}^{\top}\,(\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-transpose-product}{\text{Theorem~6 in Matrix Multiplication}}\text{)}
> \\
> &= \mathopen{}\left\lVert\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2
> && \text{(}\href{linear-algebra-vectors.html#eq-norm-dot-product}{\text{Equation~5 in Vectors}}\text{, squared)}
> \\
> &\ge 0.
> && \text{(a squared norm is nonnegative)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 2 (Checking the properties on a small Gram matrix)** For $\mathbf{A}$ in [Example 8 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#exm-gram-matrix), $\mathbf{G} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. It is symmetric: $g_{12} = g_{21} = 1$. Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, -1)$. Then
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{G} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= \begin{bmatrix} 1 & -1 \end{bmatrix} \begin{bmatrix} 1 \\ -1 \end{bmatrix}
> && \text{(} \mathbf{G} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, -1) \text{)}
> \\
> &= 2,
> && \text{(multiply and add)}
> \end{aligned}$$
>
> and $\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0, -1)$ has $\mathopen{}\left\lVert\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 = 1 + 0 + 1 = 2$, as the theorem says. The converse (every positive semidefinite matrix is a Gram matrix) is [this theorem](linear-algebra-cholesky.llms.md#thm-pd-gram).

> **NOTE:**
>
> **Corollary 1 (A self outer product is positive semidefinite)** For a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, the [self outer product](linear-algebra-orthonormal-bases.llms.md#def-self-outer-product) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}$ is [positive semidefinite](#def-positive-semidefinite).

> **NOTE:**
>
> *Proof*. Let $\mathbf{A} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}$, the $1 \times n$ [matrix](linear-algebra-matrices.llms.md#def-matrix) whose one [row](linear-algebra-matrices.llms.md#def-matrix-row) is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$. Then
>
> $$\begin{aligned}
> {\mathbf{A}}^{\top} \mathbf{A}
> &= {\mathbf{A}}^{\top} \mathbf{A}
> && \text{(definition of the Gram matrix)}
> \\
> &= {\mathopen{}\left({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\right)\mathclose{}}^{\top} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}
> && \text{(substitute } \mathbf{A} \text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}
> && \text{(the transpose of a transpose is the original matrix)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}
> && \text{(definition of the self outer product)}
> \end{aligned}$$
>
> So $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}$ is the [Gram matrix](linear-algebra-column-null-space.llms.md#def-gram-matrix) of $\mathbf{A}$, and [Theorem 1](#thm-gram-properties) says that a Gram matrix is [positive semidefinite](#def-positive-semidefinite).

> **NOTE:**
>
> **Example 3 (A quadratic form in a self outer product)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$, [the example of a self outer product](linear-algebra-orthonormal-bases.llms.md#exm-self-outer-product) found $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$, which is [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix). Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (2, -1)$. The [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}$ at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ is
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}
> &= \begin{bmatrix} 2 & -1 \end{bmatrix}
> \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}
> \begin{bmatrix} 2 \\ -1 \end{bmatrix}
> && \text{(definition of the quadratic form)}
> \\
> &= \begin{bmatrix} 2 & -1 \end{bmatrix}
> \begin{bmatrix} 0 \\ 0 \end{bmatrix}
> && \text{(} 1 \cdot 2 + 2 \cdot(-1) = 0 \text{ and } 2 \cdot 2 + 4 \cdot(-1) = 0 \text{)}
> \\
> &= 0
> && \text{(multiply and add)}
> \end{aligned}$$
>
> The quadratic form is $0$ here, which is not negative, as [Corollary 1](#cor-self-outer-product-psd) says. It is not positive either, because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ is [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors) to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$.

> **NOTE:**
>
> **Definition 2 (Positive definite matrix)** A $p \times p$ [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) $\mathbf{A}$ is **positive definite** [\[1\]](#ref-wikipedia_definite_matrix) if it satisfies both conditions:
>
> - $\mathbf{A}$ is symmetric ([Definition 3 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-symmetric-matrix)).
> - Every quadratic form ([Definition 13 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-quadratic-form)) in $\mathbf{A}$ at a nonzero vector is positive: ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} > 0$ for every vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ of length $p$.

> **NOTE:**
>
> **Example 4 (Positive definite, semidefinite, and neither)**  
>
> - The identity matrix $\mathbf{I}_p$ ([Definition 7 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix)) is positive definite: ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{I}_p \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = \sum_{i=1}^px_i^2$, which is positive unless every $x_i$ is $0$.
>
> - $\mathbf{B} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ from [Example 1](#exm-positive-semidefinite) is positive semidefinite but not positive definite: at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, -1) \neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$,
>
>   $$\begin{aligned}
>   {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{B} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} &= (1 - 1)^2 \\
>   &= 0.
>   \end{aligned}$$
>
> - $\mathbf{D} = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ is symmetric but not positive semidefinite: at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, -1)$,
>
>   $$\begin{aligned}
>   {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{D} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} &= 1 - 2 - 2 + 1 \\
>   &= -2 \\
>   &< 0.
>   \end{aligned}$$

> **NOTE:**
>
> *Remark 1* (Why the definition requires symmetry).
>
> A positive definite matrix is positive semidefinite ([Definition 1](#def-positive-semidefinite)): ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} > 0$ for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, and ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}= 0$. For example, $\mathbf{I}_p$ in [Example 4](#exm-positive-definite) is both.
>
> Some sources drop the symmetry condition from both definitions. These notes keep it, because without it a matrix can pass the quadratic-form condition and still have no real eigenvalues ([Definition 1 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#def-eigenvalue)). For example, $\mathbf{C} = \begin{bmatrix} 1 & 1 \\ -1 & 1 \end{bmatrix}$ is not symmetric, and for any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, x_2)$:
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{C} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= x_1 (x_1 + x_2) + x_2 (-x_1 + x_2)
> && \text{(multiply out the quadratic form)}
> \\
> &= x_1^2 + x_1 x_2 - x_2 x_1 + x_2^2
> && \text{(distribute)}
> \\
> &= x_1^2 + x_2^2
> && \text{(the middle terms cancel)}
> \end{aligned}$$
>
> which is positive for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. But suppose $\mathbf{C}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = \lambda\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ for a real number $\lambda$. Matching entries gives $v_1 + v_2 = \lambda v_1$ and $-v_1 + v_2 = \lambda v_2$, so $v_2 = (\lambda- 1)\, v_1$ and $-v_1 = (\lambda- 1)\, v_2$. Substituting the first into the second gives $-v_1 = (\lambda- 1)^2 v_1$, so $\mathopen{}\left(1 + (\lambda- 1)^2\right)\mathclose{} v_1 = 0$. Since $1 + (\lambda- 1)^2 > 0$, $v_1 = 0$, and then
>
> $$\begin{aligned}
> v_2 &= (\lambda- 1)\, v_1 \\
> &= 0.
> \end{aligned}$$
>
> So no real $\lambda$ has an eigenvector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.

See also [\[1\]](#ref-wikipedia_definite_matrix).

> **NOTE:**
>
> **Theorem 2 (Definiteness and eigenvalues)** Let $\mathbf{A}$ be a $p \times p$ symmetric matrix with real entries, with eigendecomposition $\mathbf{A} = \mathbf{Q}\mathbf{\Lambda}{\mathbf{Q}}^{\top}$ ([Definition 3 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#def-eigendecomposition)) and eigenvalues $\lambda_1, \ldots, \lambda_p$ on the diagonal of $\mathbf{\Lambda}$. Then:
>
> - $\mathbf{A}$ is positive semidefinite ([Definition 1](#def-positive-semidefinite)) if and only if every $\lambda_i \ge 0$.
> - $\mathbf{A}$ is positive definite ([Definition 2](#def-positive-definite)) if and only if every $\lambda_i > 0$.

> **NOTE:**
>
> *Proof*. For any vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ of length $p$, let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = {\mathbf{Q}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$. Then:
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\mathbf{Q}\mathbf{\Lambda}{\mathbf{Q}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(substitute the eigendecomposition)}
> \\
> &= {\mathopen{}\left({\mathbf{Q}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}^{\top}\mathbf{\Lambda}\mathopen{}\left({\mathbf{Q}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}
> && \text{(transpose of a product)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top}\mathbf{\Lambda}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(definition of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \text{)}
> \\
> &= \sum_{i=1}^p\lambda_i y_i^2
> && \text{(} \mathbf{\Lambda} \text{ is diagonal)}
> \end{aligned}$$
>
> The second step is [Theorem 6 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-transpose-product). Also, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$: $\mathbf{Q}{\mathbf{Q}}^{\top} = \mathbf{I}_p$ for an orthogonal matrix ([Definition 10 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-orthogonal-matrix)), so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.
>
> *If every* $\lambda_i \ge 0$, then every term $\lambda_i y_i^2 \ge 0$, so ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \ge 0$. *If every* $\lambda_i > 0$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, then some $y_i \neq 0$, so at least one term is positive and the rest are non-negative, and ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} > 0$.
>
> *Conversely*, take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i$, column $i$ of $\mathbf{Q}$, which is not $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ because it has norm 1. Then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = {\mathbf{Q}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i$ is column $i$ of ${\mathbf{Q}}^{\top}\mathbf{Q} = \mathbf{I}_p$, so $y_i = 1$ and every other entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is $0$, and the display gives ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i = \lambda_i$. So if $\mathbf{A}$ is positive semidefinite, $\lambda_i \ge 0$, and if $\mathbf{A}$ is positive definite, $\lambda_i > 0$.

> **NOTE:**
>
> **Example 5 (Reading definiteness off the eigenvalues)**  
>
> - $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ has eigenvalues $3$ and $1$ ([Example 1 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#exm-eigenvalue)), both positive, so it is positive definite.
> - $\mathbf{B} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ has eigenvalues $2$, for the eigenvector $(1, 1)$, and $0$, for the eigenvector $(1, -1)$, so it is positive semidefinite but not positive definite, as [Example 4](#exm-positive-definite) found directly.

> **NOTE:**
>
> **Definition 3 (Condition number of a positive definite matrix)** Let $\mathbf{S}$ be a $p \times p$ [positive definite matrix](#def-positive-definite) with [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) $\lambda_{\min} \le \cdots \le \lambda_{\max}$, all positive by [definiteness and eigenvalues](#thm-definite-eigenvalues). The **condition number** of $\mathbf{S}$ is
>
> $$\kappa(\mathbf{S}) \stackrel{\text{def}}{=}\frac{\lambda_{\max}}{\lambda_{\min}}.$$
>
> The condition number is at least $1$, that is, $\kappa(\mathbf{S}) \ge 1$, because $\lambda_{\max} \ge \lambda_{\min} > 0$, and $\kappa(\mathbf{S}) = 1$ exactly when all eigenvalues coincide.

> **NOTE:**
>
> **Example 6 (A condition number of 3)** $\mathbf{S} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ has [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) $3$ and $1$ ([eigenvalue example](linear-algebra-decompositions.llms.md#exm-eigenvalue)), so $\kappa(\mathbf{S}) = 3 / 1 = 3$. The [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix) $\mathbf{I}_2$ has eigenvalues $1$ and $1$, so $\kappa(\mathbf{I}_2) = 1$.

> **NOTE:**
>
> **Definition 4 (Condition number of a matrix)** The **condition number** of an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ is the [ratio](algebra-sums.llms.md#def-ratio) of its largest to its smallest [singular value](linear-algebra-decompositions.llms.md#def-singular-values), counting all $\min(n, p)$ [singular values](linear-algebra-decompositions.llms.md#def-singular-values) of $\mathbf{A}$, zeros included ([Remark 7 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#rem-svd-zero-singular-values)) [\[2\]](#ref-wikipedia_condition_number):
>
> $$\kappa(\mathbf{A}) \stackrel{\text{def}}{=}\frac{\sigma_1}{\sigma_{\min(n,p)}}.$$
>
> This generalizes [Definition 3](#def-condition-number), which covers [positive definite matrices](#def-positive-definite). For a nonzero matrix, $\kappa(\mathbf{A}) \ge 1$. When the columns of a tall matrix $\mathbf{A}$ ($n \ge p$) are [linearly dependent](linear-algebra-subspaces.llms.md#def-linearly-independent), its smallest singular value is $0$, and $\kappa(\mathbf{A}) = \infty$.

> **NOTE:**
>
> **Example 7 (The condition number of a matrix with nearly parallel columns)** Let $\mathbf{A} = \begin{bmatrix} 1 & 1 \\ 1 & 1.01 \end{bmatrix}$. Its columns, $(1, 1)$ and $(1, 1.01)$, are nearly parallel. We find its [singular values](linear-algebra-decompositions.llms.md#def-singular-values) and their [ratio](algebra-sums.llms.md#def-ratio), then repeat after multiplying every entry by $1000$:
>
> ## R
>
> ``` downlit
> entries_mcn <- c(1, 1, 1, 1.01)
> a_mcn <- matrix(entries_mcn, nrow = 2)
> svd_mcn <- svd(a_mcn)
> sv_mcn <- svd_mcn$d
> a_mcn_scaled <- 1000 * a_mcn
> svd_mcn_scaled <- svd(a_mcn_scaled)
> sv_mcn_scaled <- svd_mcn_scaled$d
> sv_mcn
> #> [1] 2.0050125 0.0049875
> sv_mcn[1] / sv_mcn[2]
> #> [1] 402.0075
> sv_mcn_scaled[1] / sv_mcn_scaled[2]
> #> [1] 402.0075
> ```
>
> ## Python
>
> ``` python
> import numpy as np
>
> a_mcn = np.array([[1.0, 1.0], [1.0, 1.01]])
> sv_mcn = np.linalg.svd(a_mcn, compute_uv=False)
> sv_mcn_scaled = np.linalg.svd(1000 * a_mcn, compute_uv=False)
> print(sv_mcn)
> #> [2.0050125 0.0049875]
> print(sv_mcn[0] / sv_mcn[1])
> #> 402.0075124842948
> print(sv_mcn_scaled[0] / sv_mcn_scaled[1])
> #> 402.00751248429236
> ```
>
> The [singular values](linear-algebra-decompositions.llms.md#def-singular-values) are 2.005 and 0.005, so $\kappa(\mathbf{A}) =$ 402. Multiplying every entry by $1000$ multiplies both singular values by $1000$, so the [condition number](#def-matrix-condition-number) is still 402.

> **NOTE:**
>
> *Remark 2* (Other condition numbers). Other [norms](linear-algebra-inner-products.llms.md#def-norm) give other [condition numbers](#def-matrix-condition-number). This definition uses the 2-norm, which is the one built from the [singular values](linear-algebra-decompositions.llms.md#def-singular-values). For a [positive definite matrix](#def-positive-definite), the singular values are the [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue), and this definition agrees with the [ratio](algebra-sums.llms.md#def-ratio) of its largest to its smallest [eigenvalue](linear-algebra-decompositions.llms.md#def-eigenvalue) in [Definition 3](#def-condition-number).

> **NOTE:**
>
> **Theorem 3 (Forming** ${\mathbf{A}}^{\top}\mathbf{A}$ squares the condition number) Let $\mathbf{A}$ be a nonzero $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with $n \ge p$. Then
>
> $$\kappa({\mathbf{A}}^{\top}\mathbf{A}) = \kappa(\mathbf{A})^2.$$

> **NOTE:**
>
> *Proof*. By [Theorem 4 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#thm-svd-evd), the [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) of the [symmetric matrix](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) ${\mathbf{A}}^{\top}\mathbf{A}$ are $\sigma_1^2 \ge \cdots \ge \sigma_p^2$, where $\sigma_1 \ge \cdots \ge \sigma_p$ are the [singular values](linear-algebra-decompositions.llms.md#def-singular-values) of $\mathbf{A}$, with zeros counted ([Remark 7 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#rem-svd-zero-singular-values)). These eigenvalues are non-negative, so for the symmetric matrix ${\mathbf{A}}^{\top}\mathbf{A}$ they are also its singular values. Therefore
>
> $$\kappa({\mathbf{A}}^{\top}\mathbf{A}) = \frac{\sigma_1^2}{\sigma_p^2} = \mathopen{}\left(\frac{\sigma_1}{\sigma_p}\right)\mathclose{}^2 = \kappa(\mathbf{A})^2.$$
>
> If $\sigma_p = 0$, both sides are $\infty$.

> **NOTE:**
>
> **Example 8 (Squaring the condition number)** For the [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ from [Example 7](#exm-matrix-condition-number), compare $\kappa(\mathbf{A})$ with $\kappa({\mathbf{A}}^{\top}\mathbf{A})$:
>
> ## R
>
> ``` downlit
> # Uses a_mcn and sv_mcn from the earlier example
> gram_cng <- crossprod(a_mcn)
> kappa_a_cng <- sv_mcn[1] / sv_mcn[2]
> svd_gram_cng <- svd(gram_cng)
> sv_gram_cng <- svd_gram_cng$d
> sv_gram_cng[1] / sv_gram_cng[2]
> #> [1] 161610
> kappa_a_cng^2
> #> [1] 161610
> ```
>
> ## Python
>
> ``` python
> # Uses a_mcn and sv_mcn from the earlier example
> gram_cng = a_mcn.T @ a_mcn
> kappa_a_cng = sv_mcn[0] / sv_mcn[1]
> sv_gram_cng = np.linalg.svd(gram_cng, compute_uv=False)
> print(sv_gram_cng[0] / sv_gram_cng[1])
> #> 161610.0400912735
> print(kappa_a_cng ** 2)
> #> 161610.04009381044
> ```
>
> The [condition number](#def-matrix-condition-number) of ${\mathbf{A}}^{\top}\mathbf{A}$ is 161610, and $\kappa(\mathbf{A})^2 =$ 161610, as [Theorem 3](#thm-condition-number-gram) says.

> **NOTE:**
>
> **Definition 5 (Ill-conditioned matrix)** A [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ is **ill-conditioned** when its [condition number](#def-matrix-condition-number) is so large that small relative changes in its entries, such as those from rounding, can change the [solution](linear-algebra-matrix-multiplication.llms.md#def-linear-system) to a [linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system) by a much larger relative amount. The relative change in the solution can be up to $\kappa(\mathbf{A})$ times the relative change in the entries. A solution computed with $\kappa(\mathbf{A}) \approx 10^k$ therefore loses about $k$ of the digits that the floating-point arithmetic carries [\[3\]](#ref-trefethen1997numerical), Lecture 12.
>
> There is no sharp threshold: how large is too large depends on how many accurate digits the answer needs.

> **NOTE:**
>
> **Definition 6 (Well-conditioned matrix)** A [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ is **well-conditioned** when its [condition number](#def-matrix-condition-number) is close to $1$, so it is not [ill-conditioned](#def-ill-conditioned).

> **NOTE:**
>
> **Example 9 (A small change in the right-hand side moves the solution a long way)** Let $\mathbf{A}$ be the [matrix](linear-algebra-matrices.llms.md#def-matrix) from [Example 7](#exm-matrix-condition-number), and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = (2, 2.01)$. The system $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ has solution $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 1)$. Change the second entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ from $2.01$ to $2.011$, and solve again:
>
> ## R
>
> ``` downlit
> # Uses a_mcn and sv_mcn from the previous example
> b_ic <- c(2, 2.01)
> b_new_ic <- c(2, 2.011)
> x_ic <- solve(a_mcn, b_ic)
> x_new_ic <- solve(a_mcn, b_new_ic)
> x_ic
> #> [1] 1 1
> x_new_ic
> #> [1] 0.9 1.1
>
> # Relative changes, measured with the Euclidean length
> db_ic <- (b_new_ic - b_ic)^2 |> sum() |> sqrt()
> nb_ic <- b_ic^2 |> sum() |> sqrt()
> dx_ic <- (x_new_ic - x_ic)^2 |> sum() |> sqrt()
> nx_ic <- x_ic^2 |> sum() |> sqrt()
> rel_b_ic <- db_ic / nb_ic
> rel_x_ic <- dx_ic / nx_ic
> c(rel_b_ic, rel_x_ic, rel_x_ic / rel_b_ic)
> #> [1] 3.526706e-04 1.000000e-01 2.835507e+02
> ```
>
> ## Python
>
> ``` python
> # Uses a_mcn and sv_mcn from the previous example
> b_ic = np.array([2.0, 2.01])
> b_new_ic = np.array([2.0, 2.011])
> x_ic = np.linalg.solve(a_mcn, b_ic)
> x_new_ic = np.linalg.solve(a_mcn, b_new_ic)
> print(x_ic)
> #> [1. 1.]
> print(x_new_ic)
> #> [0.9 1.1]
>
> # Relative changes, measured with the Euclidean length
> rel_b_ic = np.linalg.norm(b_new_ic - b_ic) / np.linalg.norm(b_ic)
> rel_x_ic = np.linalg.norm(x_new_ic - x_ic) / np.linalg.norm(x_ic)
> print(rel_b_ic, rel_x_ic, rel_x_ic / rel_b_ic)
> #> 0.0003526706147110207 0.1000000000000334 283.55070093371313
> ```
>
> The right-hand side changes by a relative amount of 0.00035, and the solution changes by a relative amount of 0.100, about 284 times as much. That amplification is what [Definition 5](#def-ill-conditioned) describes, and it cannot exceed $\kappa(\mathbf{A}) =$ 402.0.

> **NOTE:**
>
> **Theorem 4 (A positive definite matrix has a positive definite inverse)** Let $\mathbf{A}$ be a $p \times p$ positive definite matrix ([Definition 2](#def-positive-definite)) with real entries, with eigendecomposition $\mathbf{A} = \mathbf{Q}\mathbf{\Lambda}{\mathbf{Q}}^{\top}$ ([Definition 3 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#def-eigendecomposition)) and eigenvalues $\lambda_1, \ldots, \lambda_p$. Then $\mathbf{A}$ is invertible ([Definition 6 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-invertible-matrix)),
>
> $$\mathbf{A}^{-1} = \mathbf{Q}\,\mathbf{\Lambda}^{-1}\,{\mathbf{Q}}^{\top},
> \qquad
> \mathbf{\Lambda}^{-1} =
> \begin{bmatrix}
> 1/\lambda_1 & \cdots & 0           \\
> \vdots      & \ddots & \vdots      \\
> 0           & \cdots & 1/\lambda_p
> \end{bmatrix},$$
>
> and $\mathbf{A}^{-1}$ is positive definite.

> **NOTE:**
>
> *Proof*. By [Theorem 2](#thm-definite-eigenvalues), every $\lambda_i > 0$, so $\mathbf{\Lambda}^{-1}$ is well defined, and multiplying the two diagonal matrices entry by entry gives
>
> $$\begin{aligned}
> \mathbf{\Lambda}\mathbf{\Lambda}^{-1} &= \mathbf{\Lambda}^{-1}\mathbf{\Lambda} \\
> &= \mathbf{I}_p.
> \end{aligned}$$
>
> Write $\mathbf{B} = \mathbf{Q}\mathbf{\Lambda}^{-1}{\mathbf{Q}}^{\top}$. Then:
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{B}
> &= \mathbf{Q}\mathbf{\Lambda}{\mathbf{Q}}^{\top}\mathbf{Q}\mathbf{\Lambda}^{-1}{\mathbf{Q}}^{\top}
> && \text{(substitute)}
> \\
> &= \mathbf{Q}\mathbf{\Lambda}\mathbf{I}_p\mathbf{\Lambda}^{-1}{\mathbf{Q}}^{\top}
> && \text{(} {\mathbf{Q}}^{\top}\mathbf{Q} = \mathbf{I}_p \text{)}
> \\
> &= \mathbf{Q}\mathbf{\Lambda}\mathbf{\Lambda}^{-1}{\mathbf{Q}}^{\top}
> && \text{(identity matrix)}
> \\
> &= \mathbf{Q}{\mathbf{Q}}^{\top}
> && \text{(} \mathbf{\Lambda}\mathbf{\Lambda}^{-1} = \mathbf{I}_p \text{)}
> \\
> &= \mathbf{I}_p
> && \text{(} \mathbf{Q} \text{ is orthogonal)}
> \end{aligned}$$
>
> The same steps, with $\mathbf{\Lambda}^{-1}$ and $\mathbf{\Lambda}$ swapped, give $\mathbf{B}\mathbf{A} = \mathbf{I}_p$, so $\mathbf{B} = \mathbf{A}^{-1}$ ([Definition 5 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-matrix-inverse)). The steps with $\mathbf{Q}$ use [Definition 10 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-orthogonal-matrix), whose remark records that $\mathbf{Q}{\mathbf{Q}}^{\top} = \mathbf{I}_p$ too, and the identity step uses [Theorem 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-identity).
>
> $\mathbf{A}^{-1}$ is symmetric by [Corollary 1 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#cor-inverse-symmetric). For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = {\mathbf{Q}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, which is not $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$. As in the proof of [Theorem 2](#thm-definite-eigenvalues):
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\mathbf{A}^{-1}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top}\mathbf{\Lambda}^{-1}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(substitute } \mathbf{A}^{-1} = \mathbf{Q}\mathbf{\Lambda}^{-1}{\mathbf{Q}}^{\top} \text{)}
> \\
> &= \sum_{i=1}^p\frac{y_i^2}{\lambda_i}
> && \text{(} \mathbf{\Lambda}^{-1} \text{ is diagonal)}
> \\
> &> 0
> && \text{(each } \lambda_i > 0 \text{, and some } y_i \neq 0 \text{)}
> \end{aligned}$$
>
> So $\mathbf{A}^{-1}$ is positive definite.

> **NOTE:**
>
> **Example 10 (Inverting a positive definite matrix)** For $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, [Example 4 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#exm-spectral) gives $\mathbf{Q} = \frac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ and eigenvalues $3$ and $1$, so:
>
> $$\begin{aligned}
> \mathbf{A}^{-1}
> &= \frac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}
> \begin{bmatrix} 1/3 & 0 \\ 0 & 1 \end{bmatrix}
> \frac{1}{\sqrt{2}} \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}
> && \text{(substitute; } \mathbf{Q} \text{ is symmetric)}
> \\
> &= \frac{1}{2} \begin{bmatrix} 1/3 & 1 \\ 1/3 & -1 \end{bmatrix}
> \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}
> && \text{(multiply the first two matrices)}
> \\
> &= \frac{1}{2} \begin{bmatrix} 4/3 & -2/3 \\ -2/3 & 4/3 \end{bmatrix}
> && \text{(multiply)}
> \\
> &= \frac{1}{3} \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> && \text{(simplify)}
> \end{aligned}$$
>
> Multiplying out,
>
> $$\begin{aligned}
> \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \cdot\frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} &= \frac{1}{3}\begin{bmatrix} 3 & 0 \\ 0 & 3 \end{bmatrix} \\
> &= \mathbf{I}_2.
> \end{aligned}$$

> **NOTE:**
>
> **Definition 7 (Paraboloid)** A **paraboloid** [\[4\]](#ref-wikipedia_paraboloid) in $\mathbb{R}^{p+1}$ is the graph ${\mathopen{}\left\{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})) \mid \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p\right\}\mathclose{}}$ of a function
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{S} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + c,$$
>
> where $\mathbf{S}$ is a nonzero symmetric $p \times p$ matrix ([Definition 3 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-symmetric-matrix)), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \in \mathbb{R}^p$, and $c \in \mathbb{R}$. The first term is a quadratic form ([Definition 13 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-quadratic-form)).

> **NOTE:**
>
> **Definition 8 (Elliptic paraboloid)** The paraboloid of [Definition 7](#def-paraboloid) is **elliptic** if $\mathbf{S}$ is positive definite ([Definition 2](#def-positive-definite)); it is then a bowl that opens upward.

> **NOTE:**
>
> **Example 11 (A bowl with its lowest point at the origin)** Take $p = 2$, $\mathbf{S} = \mathbf{I}_2$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{2 \times 1}$ and $c = 0$. Then $\mathbf{S}$ is positive definite ([Example 4](#exm-positive-definite)), so the graph of
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{I}_2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \\
> &= x_1^2 + x_2^2
> \end{aligned}$$
>
> is an elliptic paraboloid. At $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 0$; at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 1)$, $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 2$; and $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) > 0$ at every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, so the origin is the only lowest point of the bowl. [Figure 1](#fig-paraboloid) shows the surface.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > axis_values <- seq(-2, 2, length.out = 41)
> > height <- outer(axis_values, axis_values, function(x1, x2) x1^2 + x2^2)
> >
> > plotly::plot_ly(x = ~axis_values, y = ~axis_values, z = ~t(height)) |>
> >   plotly::add_surface(showscale = FALSE) |>
> >   plotly::layout(scene = list(
> >     xaxis = list(title = "First coordinate, x1"),
> >     yaxis = list(title = "Second coordinate, x2"),
> >     zaxis = list(title = "Height, f(x)")
> >   ))
> > ```
> >
> > Figure 1: The surface $z = x_1^2 + x_2^2$ over $[-2, 2]^2$: a bowl that opens upward, with its lowest point above the origin. Horizontal slices of the bowl are circles around the origin.

# Definitions on this page

- [Definition 1 (Positive semidefinite matrix)](#def-positive-semidefinite)
- [Definition 2 (Positive definite matrix)](#def-positive-definite)
- [Definition 3 (Condition number of a positive definite matrix)](#def-condition-number)
- [Definition 4 (Condition number of a matrix)](#def-matrix-condition-number)
- [Definition 5 (Ill-conditioned matrix)](#def-ill-conditioned)
- [Definition 6 (Well-conditioned matrix)](#def-well-conditioned)
- [Definition 7 (Paraboloid)](#def-paraboloid)
- [Definition 8 (Elliptic paraboloid)](#def-elliptic-paraboloid)

Back to top

## References

\[1\]

Wikipedia contributors, “Definite matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Definite_matrix>

\[2\]

Wikipedia contributors, “Condition number — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Condition_number>

\[3\]

L. N. Trefethen and D. Bau III, *Numerical linear algebra*. SIAM, 1997. doi: [10.1137/1.9780898719574](https://doi.org/10.1137/1.9780898719574).

\[4\]

Wikipedia contributors, “Paraboloid — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Paraboloid>
