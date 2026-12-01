# Matrix-Induced Inner Products and Mahalanobis Distance

Code

Published

Last modified: 2026-12-01 00:00:10 (PST)

# 1 Matrix-induced inner products

> **NOTE:**
>
> **Definition 1 (Matrix-induced inner product (**$\mathbf{A}$-inner product)) Let $\mathbf{A}$ be a $p \times p$ [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite). The **matrix-induced inner product** (or $\mathbf{A}$-inner product) on $\mathbb{R}^p$ is the [symmetric bilinear form](linear-algebra-special-matrices.llms.md#def-symmetric-bilinear-form) of $\mathbf{A}$, used as an [inner product](linear-algebra-inner-products.llms.md#def-inner-product): [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$,
>
> $${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{A}} \stackrel{\text{def}}{=}{{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}}.$$

> **NOTE:**
>
> **Example 1 (A matrix-induced inner product calculation)** Consider the symmetric matrix
>
> $$\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}.$$
>
> For any nonzero vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, x_2) \in \mathbb{R}^2$:
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= 2 x_1^2 + 2 x_1 x_2 + 2 x_2^2
> && \text{(expand the quadratic form)}
> \\
> &= (x_1 + x_2)^2 + x_1^2 + x_2^2
> && \text{(complete the square)}
> \end{aligned}$$
>
> which is strictly positive because $x_1^2 + x_2^2 > 0$ when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Thus $\mathbf{A}$ is positive definite ([Definition 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#def-positive-definite)).
>
> For vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (3, -1)$, their inner product induced by $\mathbf{A}$ is:
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{A}}
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathbf{A}} \text{)}
> \\
> &= \begin{bmatrix} 1 & 2 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} 3 \\ -1 \end{bmatrix}
> && \text{(substitute vectors and matrix)}
> \\
> &= \begin{bmatrix} 1 & 2 \end{bmatrix} \begin{bmatrix} 2 \cdot 3 + 1 \cdot(-1) \\ 1 \cdot 3 + 2 \cdot(-1) \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \begin{bmatrix} 1 & 2 \end{bmatrix} \begin{bmatrix} 5 \\ 1 \end{bmatrix}
> && \text{(multiply and add)}
> \\
> &= 1 \cdot 5 + 2 \cdot 1
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= 7.
> && \text{(multiply and add)}
> \end{aligned}$$
>
> In contrast, the standard dot product yields:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= 1 \cdot 3 + 2 \cdot(-1) \\
> &= 1.
> \end{aligned}$$
>
> The off-diagonal entries
>
> $$\begin{aligned}
> A_{12} &= A_{21} \\
> &= 1
> \end{aligned}$$
>
> couple the coordinate directions, altering lengths and angles from their Euclidean values. When $\mathbf{A} = \mathbf{I}_p$, the matrix-induced inner product recovers the standard dot product ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{I}_p} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.

> **NOTE:**
>
> *Remark 1* (A symmetric bilinear form needs a positive definite matrix to be an inner product). [Definition 1](#def-matrix-induced-inner-product) uses the [symmetric bilinear form](linear-algebra-special-matrices.llms.md#def-symmetric-bilinear-form) of $\mathbf{A}$ as an [inner product](linear-algebra-inner-products.llms.md#def-inner-product) only when $\mathbf{A}$ is also [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite). A [symmetric matrix](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) $\mathbf{A}$ that is not positive definite has a nonzero vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with ${{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}} \le 0$. If ${{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}} < 0$, the form breaks [positivity](linear-algebra-inner-products.llms.md#def-inner-product-positivity); if ${{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}} = 0$, it breaks [definiteness](linear-algebra-inner-products.llms.md#def-inner-product-definiteness). Either way, that form is not an inner product. For example, take $\mathbf{S}$ from [Example 18 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#exm-symmetric-bilinear-form) and the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} = {(1, -1)}^{\top}$:
>
> $$\begin{aligned}
> {{B_{\mathbf{S}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right)\mathclose{}}
> &= \begin{bmatrix} 1 & -1 \end{bmatrix}
> \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}
> \begin{bmatrix} 1 \\ -1 \end{bmatrix}
> && \text{(}\href{linear-algebra-special-matrices.html#def-bilinear-form}{\text{Definition~11 in Special Matrices, Quadratic Forms and Trace}}\text{)}
> \\
> &= \begin{bmatrix} 1 & -1 \end{bmatrix}
> \begin{bmatrix} 1 \cdot 1 + 2 \cdot(-1) \\ 2 \cdot 1 + 1 \cdot(-1) \end{bmatrix}
> && \text{(multiply the matrix by } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \text{)}
> \\
> &= \begin{bmatrix} 1 & -1 \end{bmatrix}
> \begin{bmatrix} -1 \\ 1 \end{bmatrix}
> && \text{(multiply and add)}
> \\
> &= 1 \cdot(-1) + (-1) \cdot 1
> && \text{(multiply the row by the column)}
> \\
> &= -2.
> && \text{(multiply and add)}
> \end{aligned}$$
>
> The [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) of $\mathbf{S}$ is negative at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$, so $\mathbf{S}$ is not positive definite.

> **NOTE:**
>
> **Theorem 1 (Properties of the matrix-induced inner product)** For every $p \times p$ symmetric positive definite matrix $\mathbf{A}$, the function ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{A}} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ satisfies the four inner product axioms ([Definition 5 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#def-inner-product)): positivity, definiteness, linearity in the first slot, and symmetry. Thus $(\mathbb{R}^p, {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathbf{A}})$ is an inner product space ([Definition 6 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#def-inner-product-space)).
>
> Taking $\mathbf{A} = \mathbf{I}_p$ recovers the standard dot product ([Example 1 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#exm-dot-product-inner-product)), while taking $\mathbf{A} = \operatorname{diag}(c_1, \ldots, c_p)$ recovers the weighted inner product ([Example 3 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#exm-weighted-inner-product)).
>
> Conversely, every inner product on $\mathbb{R}^p$ has this form for a unique symmetric positive definite matrix $\mathbf{A}$, whose $(i, j)$ entry is $A_{ij} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}}$, where $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_p$ are the standard basis vectors ([Definition 21 in Vectors](linear-algebra-vectors.llms.md#def-indicator-vector)).

> **NOTE:**
>
> *Proof*.
>
> - **positivity**: ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathbf{A}} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \ge 0$ for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, because $\mathbf{A}$ is positive definite ([Definition 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#def-positive-definite));
> - **definiteness**: ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathbf{A}} = 0$ if and only if $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{p \times 1}$, by definition of a positive definite matrix ([Definition 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#def-positive-definite));
> - **linearity in the first slot**: for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \in \mathbb{R}^p$ and real numbers $a, b$, $$\begin{aligned}
>   {\mathopen{}\left\langle a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}}_{\mathbf{A}}
>   &= {(a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})}^{\top}\,\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}
>   && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathbf{A}} \text{)}
>   \\
>   &= (a\,{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} + b\,{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top})\,\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}
>   && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-transpose-sum}{\text{Theorem~5 in Matrix Multiplication}}\text{, }\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{, }\href{linear-algebra-matrices.html#def-matrix-transpose}{\text{Definition~6 in Matrices}}\text{)}
>   \\
>   &= a\,{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} + b\,{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}
>   && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-distrib}{\text{Theorem~2 in Matrix Multiplication}}\text{)}
>   \\
>   &= a\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}}_{\mathbf{A}} + b\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}}_{\mathbf{A}}
>   && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathbf{A}} \text{)}
>   \end{aligned}$$
> - **symmetry**: because ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is a $1 \times 1$ scalar and $\mathbf{A}$ is symmetric (${\mathbf{A}}^{\top} = \mathbf{A}$), $$\begin{aligned}
>   {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathbf{A}}
>   &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
>   && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathbf{A}} \text{)}
>   \\
>   &= {\mathopen{}\left({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}^{\top}
>   && \text{(a scalar equals its transpose)}
>   \\
>   &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}{\mathbf{A}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
>   && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-transpose-product}{\text{Theorem~6 in Matrix Multiplication}}\text{, twice)}
>   \\
>   &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
>   && \text{($\mathbf{A}$ is symmetric)}
>   \\
>   &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{A}}
>   && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathbf{A}} \text{)}
>   \end{aligned}$$
>
> For the converse, let ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ be any inner product on $\mathbb{R}^p$. Any vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$ can be written in the standard basis as $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \sum_{i=1}^px_i\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \sum_{j=1}^py_j\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ ([Definition 1 in Bases and Dimension](linear-algebra-bases.llms.md#def-basis), [Definition 21 in Vectors](linear-algebra-vectors.llms.md#def-indicator-vector)). By linearity in both slots ([Remark 1 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#rem-inner-product-other-sources)):
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> &= {\mathopen{}\left\langle \sum_{i=1}^px_i\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \sum_{j=1}^py_j\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}}
> && \text{(expand in the standard basis)}
> \\
> &= \sum_{i=1}^p\sum_{j=1}^px_i y_j\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}}
> && \text{(linearity in both slots)}
> \\
> &= \sum_{i=1}^px_i \sum_{j=1}^pA_{ij} y_j
> && \text{(define } A_{ij} \stackrel{\text{def}}{=}{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}} \text{)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}.
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \end{aligned}$$
>
> Symmetry of ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ ensures
>
> $$\begin{aligned}
> A_{ji} &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i\right\rangle\mathclose{}} \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}} \\
> &= A_{ij},
> \end{aligned}$$
>
> so $\mathbf{A}$ is symmetric ([Definition 3 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#def-symmetric-matrix)). For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} > 0$ by positivity and definiteness of the inner product, so $\mathbf{A}$ is positive definite ([Definition 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#def-positive-definite)).
>
> For uniqueness, if another matrix $\mathbf{B}$ satisfies ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\mathbf{B}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, evaluating at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ gives
>
> $$\begin{aligned}
> B_{ij} &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i}^{\top}\mathbf{B}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}} \\
> &= A_{ij},
> \end{aligned}$$
>
> so $\mathbf{B} = \mathbf{A}$.

> **NOTE:**
>
> **Example 2 (Checking the inner product axioms, and recovering the matrix from the inner product)** Take $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ from [Example 1](#exm-matrix-induced-inner-product), the vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (3, -1)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} = (0, 4)$, and the numbers $a = 2$ and $b = -3$. The code computes both sides of each axiom in [Theorem 1](#thm-matrix-induced-inner-product), and then the numbers ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}}_{\mathbf{A}}$ for the standard basis vectors.
>
> ``` downlit
> A <- matrix(c(2, 1, 1, 2), nrow = 2)
> ip <- function(x, y) drop(t(x) %*% A %*% y)
>
> x <- c(1, 2)
> y <- c(3, -1)
> z <- c(0, 4)
> a <- 2
> b <- -3
>
> c(
>   positivity = ip(x, x),
>   symmetry_xy = ip(x, y),
>   symmetry_yx = ip(y, x),
>   linearity_left = ip(a * x + b * y, z),
>   linearity_right = a * ip(x, z) + b * ip(y, z)
> )
> #>      positivity     symmetry_xy     symmetry_yx  linearity_left linearity_right 
> #>              14               7               7              28              28
>
> e <- diag(2)
> recovered <- outer(1:2, 1:2, Vectorize(function(i, j) ip(e[, i], e[, j])))
> recovered
> #>      [,1] [,2]
> #> [1,]    2    1
> #> [2,]    1    2
> ```
>
> The inner product of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with itself is 14, which is positive. The two orders give the same number, 7 and 7. Both sides of the linearity axiom equal 28. The matrix of numbers ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right\rangle\mathclose{}}_{\mathbf{A}}$ is equal to $\mathbf{A}$, as the converse in [Theorem 1](#thm-matrix-induced-inner-product) says.

# 2 Matrix-induced norms

> **NOTE:**
>
> **Definition 2 (Matrix-induced norm,** $\mathbf{A}$-norm) Let $\mathbf{A}$ be a $p \times p$ [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite). The **matrix-induced norm**, or $\mathbf{A}$-norm, on $\mathbb{R}^p$ is the [induced norm](linear-algebra-inner-products.llms.md#def-induced-norm) of the [matrix-induced inner product](#def-matrix-induced-inner-product) ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathbf{A}}$: for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$,
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_{\mathbf{A}} \stackrel{\text{def}}{=}\sqrt{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathbf{A}}}.$$

> **NOTE:**
>
> **Example 3 (A matrix-induced norm calculation)** Take the [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite) $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ of [Example 1](#exm-matrix-induced-inner-product) and the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$. Then
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_{\mathbf{A}}
> &= \sqrt{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathbf{A}}}
> && \text{(}\href{#def-matrix-induced-norm}{\text{Definition~2}}\text{)}
> \\
> &= \sqrt{{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}
> && \text{(}\href{#def-matrix-induced-inner-product}{\text{Definition~1}}\text{)}
> \\
> &= \sqrt{\begin{bmatrix} 1 & 2 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \end{bmatrix}}
> && \text{(substitute the vector and the matrix)}
> \\
> &= \sqrt{\begin{bmatrix} 1 & 2 \end{bmatrix} \begin{bmatrix} 2 \cdot 1 + 1 \cdot 2 \\ 1 \cdot 1 + 2 \cdot 2 \end{bmatrix}}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \sqrt{\begin{bmatrix} 1 & 2 \end{bmatrix} \begin{bmatrix} 4 \\ 5 \end{bmatrix}}
> && \text{(multiply and add)}
> \\
> &= \sqrt{1 \cdot 4 + 2 \cdot 5}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \sqrt{14}.
> && \text{(multiply and add)}
> \end{aligned}$$
>
> The [Euclidean norm](linear-algebra-vectors.llms.md#def-euclidean-norm) of the same vector is $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \sqrt{1^2 + 2^2} = \sqrt{5}$, so the $\mathbf{A}$-norm of this vector is larger than its Euclidean norm.

> **NOTE:**
>
> **Example 4 (A symmetric matrix that induces no norm)** The [symmetric matrix](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) $\mathbf{B} = \operatorname{diag}(1, -1)$ is not [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite), so it has no [matrix-induced norm](#def-matrix-induced-norm). The [square root](algebra-basics.llms.md#def-square-root) $\sqrt{{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{B} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}$ is undefined at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0, 1)$:
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{B} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= 1 \cdot 0^2 + (-1) \cdot 1^2
> && \text{(expand the quadratic form)}
> \\
> &= -1,
> && \text{(multiply and add)}
> \end{aligned}$$
>
> and $-1$ has no square root in $\mathbb{R}$.

# 3 Mahalanobis distance

> **NOTE:**
>
> **Lemma 1 (The quadratic form of the inverse of a positive definite matrix is nonnegative)** Let $\mathbf{\Sigma}$ be a $p \times p$ [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite), and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ be vectors in $\mathbb{R}^p$. The [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) of the [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$ at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ is nonnegative, and it is zero exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$:
>
> $${(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}) \ge 0,
> \quad \text{with equality} \iff \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}.
> \tag{1}$$

> **NOTE:**
>
> *Proof*. The [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$ exists and is [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite), by [Theorem 4 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-pd-inverse). If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$, then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} \neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, so the [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) is positive, by the definition of a [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite). If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$, then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, and the quadratic form is $0$.

> **NOTE:**
>
> **Example 5 (The quadratic form for a 2 by 2 matrix is a sum of squares)** Take $\mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, whose [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) [Example 10 in Definite Matrices](linear-algebra-definite-matrices.llms.md#exm-pd-inverse) computes as ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} = \frac{1}{3} \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}$. Write $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} = (a, b)$. The [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) is
>
> $$\begin{aligned}
> {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})
> &= \frac{1}{3} \begin{bmatrix} a & b \end{bmatrix}
> \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> \begin{bmatrix} a \\ b \end{bmatrix}
> && \text{(}\href{linear-algebra-special-matrices.html#def-quadratic-form}{\text{Definition~13 in Special Matrices, Quadratic Forms and Trace}}\text{)}
> \\
> &= \frac{1}{3} \begin{bmatrix} a & b \end{bmatrix}
> \begin{bmatrix} 2a - b \\ -a + 2b \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \frac{1}{3} \mathopen{}\left(2a^2 - 2ab + 2b^2\right)\mathclose{}
> && \text{(multiply and add)}
> \\
> &= \frac{1}{3} \mathopen{}\left(a^2 + b^2 + (a - b)^2\right)\mathclose{}.
> && \text{(} 2a^2 - 2ab + 2b^2 = a^2 + b^2 + (a^2 - 2ab + b^2) \text{)}
> \end{aligned}
> \tag{2}$$
>
> Each of the three [squares](algebra-basics.llms.md#def-square) is at least $0$, so the quadratic form is at least $0$, as [Lemma 1](#lem-mahalanobis-nonneg) says. It is $0$ only when $a = 0$ and $b = 0$, that is, when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$.

> **NOTE:**
>
> **Definition 3 (Mahalanobis distance)** Let $\mathbf{\Sigma}$ be a $p \times p$ [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite). Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ be vectors in [real coordinate space](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathbb{R}^p$. The **Mahalanobis distance** $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ with respect to $\mathbf{\Sigma}$ [\[1\]](#ref-wikipedia_mahalanobis_distance) is the [square root](algebra-basics.llms.md#def-square-root) of the [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) of the [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$ at the difference $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$:
>
> $$\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}) \stackrel{\text{def}}{=}\sqrt{{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}
> \tag{3}$$

> **NOTE:**
>
> *Remark 2* (The Mahalanobis distance is defined for every pair of vectors). By [Lemma 1](#lem-mahalanobis-nonneg), the [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) in [Equation 3](#eq-mahalanobis) is nonnegative, so its [square root](algebra-basics.llms.md#def-square-root) is defined. The [Mahalanobis distance](#def-mahalanobis) has the form of a [matrix-induced norm](#def-matrix-induced-norm), with ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$ in the role of the [matrix](linear-algebra-matrices.llms.md#def-matrix) and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ in the role of the vector.
>
> In statistics, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ is usually the [population mean](https://morrison-lab.github.io/pds/expectation.html#def-expectation) of a random vector. $\mathbf{\Sigma}$ is then that vector’s [variance matrix](https://morrison-lab.github.io/pds/variance-covariance.html#def-cov-vec-x). The [multivariate Gaussian distribution](https://morrison-lab.github.io/pds/multivariate-gaussian.html#def-mvn) uses the Mahalanobis distance that way.

> **NOTE:**
>
> **Example 6 (Two points at the same Euclidean distance and different Mahalanobis distances)** Take the [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite) $\mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, whose [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) [Example 10 in Definite Matrices](linear-algebra-definite-matrices.llms.md#exm-pd-inverse) computes as ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} = \frac{1}{3} \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}$, and take the center $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. The [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= (1, 1)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}= (1, -1)$ are both at [Euclidean distance](linear-algebra-vectors.llms.md#def-euclidean-distance) $\sqrt{2}$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Their [Mahalanobis distances](#def-mahalanobis) from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ with respect to $\mathbf{\Sigma}$ differ:
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})^2
> &= \frac{1}{3} \begin{bmatrix} 1 & 1 \end{bmatrix}
> \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> \begin{bmatrix} 1 \\ 1 \end{bmatrix}
> && \text{(}\href{#eq-mahalanobis}{\text{Equation~3}}\text{, squared)}
> \\
> &= \frac{1}{3} \begin{bmatrix} 1 & 1 \end{bmatrix}
> \begin{bmatrix} 1 \\ 1 \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \frac{2}{3},
> && \text{(multiply and add)}
> \\
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})^2
> &= \frac{1}{3} \begin{bmatrix} 1 & -1 \end{bmatrix}
> \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> \begin{bmatrix} 1 \\ -1 \end{bmatrix}
> && \text{(}\href{#eq-mahalanobis}{\text{Equation~3}}\text{, squared)}
> \\
> &= \frac{1}{3} \begin{bmatrix} 1 & -1 \end{bmatrix}
> \begin{bmatrix} 3 \\ -3 \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= 2.
> && \text{(multiply and add)}
> \end{aligned}
> \tag{4}$$
>
> So $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \sqrt{2/3}$. Also $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \sqrt{2}$. $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ is an [eigenvector](linear-algebra-decompositions.llms.md#def-eigenvector) of $\mathbf{\Sigma}$ for its larger [eigenvalue](linear-algebra-decompositions.llms.md#def-eigenvalue), $3$ ([Example 4 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#exm-spectral)). $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ is closer to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ in Mahalanobis distance than $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is. [Figure 1](#fig-mahalanobis-contours) draws the points at Mahalanobis distance $1$ and $\sqrt{2}$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. It also draws the [circle](linear-algebra-vectors.llms.md#def-circle) of Euclidean radius $\sqrt{2}$ through both points.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > covmat <- c(2, 1, 1, 2) |> matrix(nrow = 2)
> > # chol() gives the upper triangular factor with covmat = t(upper) %*% upper.
> > # If z runs over the unit circle, x = t(upper) %*% z runs over the points
> > # whose Mahalanobis distance from 0 is 1.
> > upper <- chol(covmat)
> > top_left <- upper[1, 1] # nolint: base_subset_linter. upper is a matrix.
> > top_right <- upper[1, 2] # nolint: base_subset_linter. upper is a matrix.
> > bottom_right <- upper[2, 2] # nolint: base_subset_linter. upper is a matrix.
> > angle <- seq(0, 2 * pi, length.out = 400)
> > unit_contour <- tibble::tibble(angle) |>
> >   dplyr::mutate(
> >     unit_x1 = top_left * cos(angle),
> >     unit_x2 = top_right * cos(angle) + bottom_right * sin(angle)
> >   )
> > inner <- unit_contour |>
> >   dplyr::mutate(
> >     x1 = unit_x1,
> >     x2 = unit_x2,
> >     curve = "Mahalanobis distance 1"
> >   )
> > outer <- unit_contour |>
> >   dplyr::mutate(
> >     x1 = sqrt(2) * unit_x1,
> >     x2 = sqrt(2) * unit_x2,
> >     curve = "Mahalanobis distance sqrt(2)"
> >   )
> > circle <- unit_contour |>
> >   dplyr::mutate(
> >     x1 = sqrt(2) * cos(angle),
> >     x2 = sqrt(2) * sin(angle),
> >     curve = "Euclidean distance sqrt(2)"
> >   )
> > curves <- dplyr::bind_rows(inner, outer, circle) |>
> >   labelled::set_variable_labels(
> >     x1 = "first coordinate",
> >     x2 = "second coordinate"
> >   )
> > points <- tibble::tribble(
> >   ~x1, ~x2, ~label,
> >   1, 1, "u = (1, 1)",
> >   1, -1, "v = (1, -1)"
> > )
> > linetypes <- c(
> >   "Mahalanobis distance 1" = "solid",
> >   "Mahalanobis distance sqrt(2)" = "solid",
> >   "Euclidean distance sqrt(2)" = "dashed"
> > )
> >
> > curves |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_path(
> >     mapping = ggplot2::aes(colour = curve, linetype = curve)
> >   ) +
> >   ggplot2::geom_point(data = points, size = 3) +
> >   ggplot2::geom_text(
> >     data = points,
> >     mapping = ggplot2::aes(label = label),
> >     nudge_x = 0.6,
> >     nudge_y = 0.15
> >   ) +
> >   ggplot2::scale_linetype_manual(values = linetypes) +
> >   ggplot2::coord_fixed() +
> >   ggplot2::labs(colour = NULL, linetype = NULL) +
> >   ggplot2::theme(legend.position = "bottom", legend.direction = "vertical")
> > ```
> >
> > [![Two nested ovals centered at the origin, drawn on equal axes, both tilted along the diagonal line where the two coordinates are equal. The inner oval is the set of points at Mahalanobis distance 1 and the outer oval the set at Mahalanobis distance square root of 2. A dashed circle of radius square root of 2 is also centered at the origin. The point (1, 1) lies on the circle and inside the inner oval. The point (1, -1) lies on the circle and on the outer oval.](linear-algebra-mahalanobis_files/figure-html/mahalanobis-contours-plot-1.png)](linear-algebra-mahalanobis_files/figure-html/mahalanobis-contours-plot-1.png "Figure 1: Points at Mahalanobis distance 1 and \sqrt{2} from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}} with respect to \mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} (solid), and the circle of Euclidean radius \sqrt{2} (dashed). The points \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} and \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} are both on the circle, but only \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} is on the outer solid curve.")
> >
> > Figure 1: [Points](linear-algebra-vectors.llms.md#def-real-coordinate-space) at [Mahalanobis distance](#def-mahalanobis) $1$ and $\sqrt{2}$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ with respect to $\mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ (solid), and the [circle](linear-algebra-vectors.llms.md#def-circle) of Euclidean radius $\sqrt{2}$ (dashed). The points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ are both on the circle, but only $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is on the outer solid curve.

> **NOTE:**
>
> **Definition 4 (Squared Mahalanobis distance)** Let $\mathbf{\Sigma}$ be a $p \times p$ [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite), and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ be vectors in $\mathbb{R}^p$. The **squared Mahalanobis distance** $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})^2$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ with respect to $\mathbf{\Sigma}$ [\[1\]](#ref-wikipedia_mahalanobis_distance) is the [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) of the [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$ at the difference $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$:
>
> $$\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})^2 \stackrel{\text{def}}{=}{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})
> \tag{5}$$
>
> The notation agrees with [Equation 3](#eq-mahalanobis): the quadratic form is nonnegative by [Lemma 1](#lem-mahalanobis-nonneg), so it is the [square](algebra-basics.llms.md#def-square) of its own [square root](algebra-basics.llms.md#def-square-root), the [Mahalanobis distance](#def-mahalanobis) $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})$.

> **NOTE:**
>
> **Example 7 (The squared Mahalanobis distance is not a metric)** Take $\mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= (1, 1)$ from [Example 6](#exm-mahalanobis), which found $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})^2 = 2/3$. The [squared Mahalanobis distance](#def-mahalanobis-squared) is zero only from a [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) to itself, by [Lemma 1](#lem-mahalanobis-nonneg), but it fails [Equation 8 in Vectors](linear-algebra-vectors.llms.md#eq-metric-triangle) for the points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= (2, 2)$:
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})^2
> &= \frac{1}{3} \begin{bmatrix} 2 & 2 \end{bmatrix}
> \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> \begin{bmatrix} 2 \\ 2 \end{bmatrix}
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{)}
> \\
> &= \frac{1}{3} \begin{bmatrix} 2 & 2 \end{bmatrix}
> \begin{bmatrix} 2 \\ 2 \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \frac{8}{3},
> && \text{(multiply and add)}
> \\
> \Delta_{\mathbf{\Sigma}}(2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}})^2
> &= \frac{1}{3} \begin{bmatrix} 1 & 1 \end{bmatrix}
> \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> \begin{bmatrix} 1 \\ 1 \end{bmatrix}
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{, } 2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\text{)}
> \\
> &= \frac{2}{3}.
> && \text{(as in }\href{#exm-mahalanobis}{\text{Example~6}}\text{)}
> \end{aligned}
> \tag{6}$$
>
> Going through $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ gives $\Delta_{\mathbf{\Sigma}}(2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}})^2 + \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})^2 = 2/3 + 2/3 = 4/3$, which is less than the direct value $8/3$. So the squared Mahalanobis distance is not a [metric](linear-algebra-vectors.llms.md#def-distance-metric). The [Mahalanobis distance](#def-mahalanobis) itself meets [Equation 8 in Vectors](linear-algebra-vectors.llms.md#eq-metric-triangle) here with equality, since $\sqrt{8/3} = \sqrt{4 \cdot 2/3} = 2 \sqrt{2/3}$. [Figure 2](#fig-mahalanobis-squared) draws the three points and the squared distances between them.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > sigma_entries <- c(2, 1, 1, 2)
> > sigma <- matrix(sigma_entries, nrow = 2)
> > sigma_inv <- solve(sigma)
> >
> > squared_points <- tibble::tribble(
> >   ~x1, ~x2, ~label, ~label1, ~label2,
> >   0, 0, "0 = (0, 0)", -0.2, 0.3,
> >   1, 1, "u = (1, 1)", 0.55, 1.3,
> >   2, 2, "2u = (2, 2)", 1.7, 2.3
> > ) |>
> >   labelled::set_variable_labels(
> >     x1 = "first coordinate",
> >     x2 = "second coordinate"
> >   )
> > # one row per pair: 0 to u, u to 2u, and 0 to 2u
> > squared_sides <- tibble::tribble(
> >   ~start1, ~start2, ~end1, ~end2, ~mid1, ~mid2, ~path,
> >   0, 0, 1, 1, 0.3, 0.7, "segment",
> >   1, 1, 2, 2, 1.3, 1.7, "segment",
> >   0, 0, 2, 2, 1.35, 0.65, "curve"
> > )
> > diffs <- squared_sides |>
> >   dplyr::transmute(d1 = end1 - start1, d2 = end2 - start2) |>
> >   as.matrix()
> > quads <- rowSums((diffs %*% sigma_inv) * diffs)
> > squared_sides <- squared_sides |>
> >   dplyr::mutate(
> >     squared = quads,
> >     rounded = round(squared, 2),
> >     length = format(rounded, nsmall = 2)
> >   ) |>
> >   labelled::set_variable_labels(
> >     start1 = "first coordinate",
> >     start2 = "second coordinate"
> >   )
> > straight <- squared_sides |> dplyr::filter(path == "segment")
> > curved <- squared_sides |> dplyr::filter(path == "curve")
> >
> > squared_points |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_segment(
> >     data = straight,
> >     mapping = ggplot2::aes(x = start1, y = start2, xend = end1, yend = end2)
> >   ) +
> >   ggplot2::geom_curve(
> >     data = curved,
> >     mapping = ggplot2::aes(x = start1, y = start2, xend = end1, yend = end2),
> >     curvature = 0.3
> >   ) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::geom_label(
> >     mapping = ggplot2::aes(x = label1, y = label2, label = label)
> >   ) +
> >   ggplot2::geom_label(
> >     data = squared_sides,
> >     mapping = ggplot2::aes(x = mid1, y = mid2, label = length)
> >   ) +
> >   ggplot2::coord_fixed(clip = "off")
> > ```
> >
> > [![Three points on equal axes along the diagonal line where the two coordinates are equal: the origin, u at (1, 1) and 2u at (2, 2). Straight segments join the origin to u and u to 2u, and each is labeled with its squared Mahalanobis distance, 0.67, for the matrix with diagonal entries 2 and off-diagonal entries 1. A curve below the line joins the origin to 2u and is labeled 2.67, which is more than 0.67 plus 0.67.](linear-algebra-mahalanobis_files/figure-html/mahalanobis-squared-plot-1.png)](linear-algebra-mahalanobis_files/figure-html/mahalanobis-squared-plot-1.png "Figure 2: The squared Mahalanobis distances between the points \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} and 2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} of Example 7. The squared distance on the curved side, from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}} to 2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, is more than the sum of the squared distances on the two straight sides.")
> >
> > Figure 2: The [squared Mahalanobis distances](#def-mahalanobis-squared) between the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ of [Example 7](#exm-mahalanobis-squared). The squared distance on the curved side, from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to $2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$, is more than the [sum](algebra-sums.llms.md#def-summation) of the squared distances on the two straight sides.

> **NOTE:**
>
> **Example 8 (Mahalanobis distance for diagonal matrices)** Let $\mathbf{\Sigma}$ be a [diagonal matrix](linear-algebra-special-matrices.llms.md#def-diagonal-matrix) with positive [diagonal entries](linear-algebra-matrix-multiplication.llms.md#def-diagonal-entry) $\sigma^2_1, \ldots, \sigma^2_p$. Its [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$ is diagonal with diagonal entries $1/\sigma^2_1, \ldots, 1/\sigma^2_p$, because the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) of the two diagonal matrices is $\mathbf{I}_p$. The [quadratic form](linear-algebra-special-matrices.llms.md#def-quadratic-form) in [Equation 3](#eq-mahalanobis) then has no cross terms:
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})^2
> &= {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{)}
> \\
> &= \sum_{i=1}^p\frac{1}{\sigma^2_i} (x_i - \mu_i)^2
> && \text{(} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} \text{ is diagonal)}
> \\
> &= \sum_{i=1}^p\frac{(x_i - \mu_i)^2}{\sigma^2_i}.
> && \text{(write each term as one fraction)}
> \end{aligned}
> \tag{7}$$
>
> Two special cases follow.
>
> - If $\mathbf{\Sigma} = \mathbf{I}_p$, every $\sigma^2_i = 1$, so $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})^2 = \sum_{i=1}^p(x_i - \mu_i)^2$. The [Mahalanobis distance](#def-mahalanobis) is then the [Euclidean distance](linear-algebra-vectors.llms.md#def-euclidean-distance) from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$.
> - If $\mathbf{\Sigma} = \sigma^2\mathbf{I}_p$ with $\sigma> 0$, every $\sigma^2_i = \sigma^2$, so $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})$ is the Euclidean distance divided by $\sigma$.
>
> In general, [Equation 7](#eq-mahalanobis-diagonal) measures the difference in coordinate $i$ in units of $\sigma_i = \sqrt{\sigma^2_i}$. In statistics, $\sigma^2_i$ is the [variance](https://morrison-lab.github.io/pds/variance-covariance.html#def-variance) of coordinate $i$, so each difference is measured in standard deviations. [Figure 3](#fig-mahalanobis-diagonal) draws the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) at Mahalanobis distance $1$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ for $\mathbf{\Sigma} = \mathbf{I}_2$ and for a diagonal $\mathbf{\Sigma}$ with $\sigma^2_1 = 4$ and $\sigma^2_2 = 1$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > angle <- seq(0, 2 * pi, length.out = 400)
> > cos_angle <- cos(angle)
> > sin_angle <- sin(angle)
> > wide_cos <- 2 * cos_angle
> > identity_curve <- tibble::tibble(
> >   x1 = cos_angle,
> >   x2 = sin_angle,
> >   curve = "identity matrix"
> > )
> > diagonal_curve <- tibble::tibble(
> >   x1 = wide_cos,
> >   x2 = sin_angle,
> >   curve = "diagonal entries 4 and 1"
> > )
> > curves <- dplyr::bind_rows(identity_curve, diagonal_curve) |>
> >   labelled::set_variable_labels(
> >     x1 = "first coordinate",
> >     x2 = "second coordinate"
> >   )
> >
> > curves |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2, colour = curve, linetype = curve) +
> >   ggplot2::geom_path() +
> >   ggplot2::coord_fixed() +
> >   ggplot2::labs(colour = NULL, linetype = NULL) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > [![Two closed curves centered at the origin, drawn on equal axes. A circle of radius 1 is the set of points at Mahalanobis distance 1 for the identity matrix. An ellipse with semi-axes 2 along the first coordinate and 1 along the second is the set of points at Mahalanobis distance 1 for the diagonal matrix with diagonal entries 4 and 1. The ellipse's axes lie along the coordinate axes.](linear-algebra-mahalanobis_files/figure-html/mahalanobis-diagonal-plot-1.png)](linear-algebra-mahalanobis_files/figure-html/mahalanobis-diagonal-plot-1.png "Figure 3: Points at Mahalanobis distance 1 from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}} for \mathbf{\Sigma} = \mathbf{I}_2 (a circle) and for the diagonal \mathbf{\Sigma} with diagonal entries 4 and 1 (an ellipse with its axes along the coordinate axes).")
> >
> > Figure 3: [Points](linear-algebra-vectors.llms.md#def-real-coordinate-space) at [Mahalanobis distance](#def-mahalanobis) $1$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ for $\mathbf{\Sigma} = \mathbf{I}_2$ (a [circle](linear-algebra-vectors.llms.md#def-circle)) and for the diagonal $\mathbf{\Sigma}$ with [diagonal entries](linear-algebra-matrix-multiplication.llms.md#def-diagonal-entry) $4$ and $1$ (an [ellipse](linear-algebra-vectors.llms.md#def-ellipse) with its axes along the coordinate axes).

> **NOTE:**
>
> **Theorem 2 (The Mahalanobis distance is symmetric)** Let $\mathbf{\Sigma}$ be a $p \times p$ [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite), and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ be vectors in $\mathbb{R}^p$. The [Mahalanobis distance](#def-mahalanobis) from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ equals the Mahalanobis distance from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $$\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}) = \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}).
> \tag{8}$$

> **NOTE:**
>
> *Proof*. Write $\mathbf{B} = {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$. Then:
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})^2
> &= {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})}^{\top} \mathbf{B} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{)}
> \\
> &= {\mathopen{}\left(-(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})\right)\mathclose{}}^{\top} \mathbf{B} \mathopen{}\left(-(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})\right)\mathclose{}
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= -(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}) \text{)}
> \\
> &= (-1)^2 \, {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} \mathbf{B} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})
> && \text{(move each scalar } -1 \text{ out of the product)}
> \\
> &= {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} \mathbf{B} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})
> && \text{(} (-1)^2 = 1 \text{)}
> \\
> &= \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})^2.
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{)}
> \end{aligned}
> \tag{9}$$
>
> Both [Mahalanobis distances](#def-mahalanobis) are nonnegative [square roots](algebra-basics.llms.md#def-square-root). Two nonnegative numbers are the same number when their [squares](algebra-basics.llms.md#def-square) agree. So the two Mahalanobis distances agree.

> **NOTE:**
>
> **Example 9 (Swapping the two points of a Mahalanobis distance)** Take $\mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= (1, 1)$ from [Example 6](#exm-mahalanobis). The [Mahalanobis distance](#def-mahalanobis) from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ uses the difference $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= (-1, -1)$:
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}})^2
> &= \frac{1}{3} \begin{bmatrix} -1 & -1 \end{bmatrix}
> \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> \begin{bmatrix} -1 \\ -1 \end{bmatrix}
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{)}
> \\
> &= \frac{1}{3} \begin{bmatrix} -1 & -1 \end{bmatrix}
> \begin{bmatrix} -1 \\ -1 \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \frac{2}{3}.
> && \text{(multiply and add)}
> \end{aligned}
> \tag{10}$$
>
> That value equals $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})^2$ from [Example 6](#exm-mahalanobis). [Theorem 2](#thm-mahalanobis-symmetric) says the two values agree. So the Mahalanobis distance meets [Equation 7 in Vectors](linear-algebra-vectors.llms.md#eq-metric-symmetric), the symmetry condition in the definition of a [metric](linear-algebra-vectors.llms.md#def-distance-metric).

> **NOTE:**
>
> **Corollary 1 (The Mahalanobis distance is a metric)** Let $\mathbf{\Sigma}$ be a $p \times p$ [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite). The [Mahalanobis distance](#def-mahalanobis) $\Delta_{\mathbf{\Sigma}}$ is a [metric](linear-algebra-vectors.llms.md#def-distance-metric) on $\mathbb{R}^p$. That is, [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ in $\mathbb{R}^p$:
>
> $$\begin{gathered}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 0 \iff \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}},
> \\
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}),
> \\
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) \le \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}).
> \end{gathered}
> \tag{11}$$

> **NOTE:**
>
> *Proof*. By [Theorem 4 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-pd-inverse), ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}$ is [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite), so it has a [matrix-induced norm](#def-matrix-induced-norm) $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{}_{{\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}}$, which is a [norm](linear-algebra-inner-products.llms.md#def-norm) because it is [induced](linear-algebra-inner-products.llms.md#def-induced-norm) by an [inner product](linear-algebra-inner-products.llms.md#def-inner-product). For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ in $\mathbb{R}^p$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}\right\rVert\mathclose{}_{{\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}}
> &= \sqrt{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}\right\rangle\mathclose{}}_{{\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}}}
> && \text{(definition of the matrix-induced norm)}
> \\
> &= \sqrt{{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}
> && \text{(definition of the matrix-induced inner product)}
> \\
> &= \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}).
> && \text{(}\href{#eq-mahalanobis}{\text{Equation~3}}\text{)}
> \end{aligned}
> \tag{12}$$
>
> So the [Mahalanobis distance](#def-mahalanobis) is the distance induced by the norm $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{}_{{\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1}}$, and [Theorem 6 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#thm-norm-metric) applies. Its second condition, [Equation 7 in Vectors](linear-algebra-vectors.llms.md#eq-metric-symmetric), gives [Theorem 2](#thm-mahalanobis-symmetric) again.

> **NOTE:**
>
> **Example 10 (The triangle inequality for a Mahalanobis distance)** Take $\mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= (1, 1)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}= (1, -1)$ from [Example 6](#exm-mahalanobis), which found $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \sqrt{2/3}$ and $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}) = \sqrt{2}$. The [Mahalanobis distance](#def-mahalanobis) from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ uses the difference $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}= (0, 2)$:
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}})^2
> &= \frac{1}{3} \begin{bmatrix} 0 & 2 \end{bmatrix}
> \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}
> \begin{bmatrix} 0 \\ 2 \end{bmatrix}
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{)}
> \\
> &= \frac{1}{3} \begin{bmatrix} 0 & 2 \end{bmatrix}
> \begin{bmatrix} -2 \\ 4 \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \frac{8}{3}.
> && \text{(multiply and add)}
> \end{aligned}
> \tag{13}$$
>
> So $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}) = \sqrt{8/3} \approx 1.63$. Going through $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is longer: $\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) + \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}) = \sqrt{2/3} + \sqrt{2} \approx 0.82 + 1.41 = 2.23$. So [Equation 8 in Vectors](linear-algebra-vectors.llms.md#eq-metric-triangle) holds for these three [points](linear-algebra-vectors.llms.md#def-real-coordinate-space), as [Corollary 1](#cor-mahalanobis-metric) says. [Figure 4](#fig-mahalanobis-metric) draws the three points and the Mahalanobis distances between them.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > sigma_entries <- c(2, 1, 1, 2)
> > sigma <- matrix(sigma_entries, nrow = 2)
> > sigma_inv <- solve(sigma)
> > origin <- c(0, 0)
> > u <- c(1, 1)
> > v <- c(1, -1)
> > # one row per side: 0 to u, 0 to v, u to v
> > # rbind builds a numeric matrix here, not a data frame
> > diffs <- rbind(origin - u, origin - v, u - v) # nolint: undesirable_function.
> > quads <- rowSums((diffs %*% sigma_inv) * diffs)
> > dists <- sqrt(quads)
> >
> > metric_points <- tibble::tribble(
> >   ~x1, ~x2, ~label, ~label1, ~label2,
> >   0, 0, "0 = (0, 0)", -0.1, 0.2,
> >   1, 1, "u = (1, 1)", 1, 1.2,
> >   1, -1, "v = (1, -1)", 1, -1.2
> > ) |>
> >   labelled::set_variable_labels(
> >     x1 = "first coordinate",
> >     x2 = "second coordinate"
> >   )
> > metric_sides <- tibble::tribble(
> >   ~start1, ~start2, ~end1, ~end2, ~mid1, ~mid2,
> >   0, 0, 1, 1, 0.35, 0.6,
> >   0, 0, 1, -1, 0.35, -0.6,
> >   1, 1, 1, -1, 1.2, 0
> > ) |>
> >   dplyr::mutate(
> >     distance = dists,
> >     rounded = round(distance, 2),
> >     length = format(rounded, nsmall = 2)
> >   )
> >
> > metric_points |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::geom_segment(
> >     data = metric_sides,
> >     mapping = ggplot2::aes(x = start1, y = start2, xend = end1, yend = end2)
> >   ) +
> >   ggplot2::geom_label(
> >     mapping = ggplot2::aes(x = label1, y = label2, label = label)
> >   ) +
> >   ggplot2::geom_label(
> >     data = metric_sides,
> >     mapping = ggplot2::aes(x = mid1, y = mid2, label = length)
> >   ) +
> >   ggplot2::coord_fixed(clip = "off")
> > ```
> >
> > [![Three points on equal axes: the origin, u at (1, 1) and v at (1, -1), joined by a triangle. Each side is labeled with its Mahalanobis distance for the matrix with diagonal entries 2 and off-diagonal entries 1: 0.82 from the origin to u, 1.41 from the origin to v, and 1.63 from u to v, which is less than 0.82 plus 1.41.](linear-algebra-mahalanobis_files/figure-html/mahalanobis-metric-plot-1.png)](linear-algebra-mahalanobis_files/figure-html/mahalanobis-metric-plot-1.png "Figure 4: The Mahalanobis distances between the points \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} and \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} of Example 10. The side from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} to \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} is shorter than the two other sides together.")
> >
> > Figure 4: The [Mahalanobis distances](#def-mahalanobis) between the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ of [Example 10](#exm-mahalanobis-metric). The side from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is shorter than the two other sides together.

# 4 Eigendecomposition and whitening

> **NOTE:**
>
> **Theorem 3 (The squared Mahalanobis distance is a weighted sum of squared eigenvector coordinates)** Let $\mathbf{\Sigma}$ be a $p \times p$ [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite) with [eigendecomposition](linear-algebra-decompositions.llms.md#def-eigendecomposition) $\mathbf{\Sigma} = \mathbf{Q}\mathbf{\Lambda}{\mathbf{Q}}^{\top}$, where $\mathbf{Q}$ has [columns](linear-algebra-matrices.llms.md#def-matrix-column) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_p$ and $\mathbf{\Lambda}$ has [diagonal entries](linear-algebra-matrix-multiplication.llms.md#def-diagonal-entry) $\lambda_1, \ldots, \lambda_p$. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ be vectors in $\mathbb{R}^p$. The [squared Mahalanobis distance](#def-mahalanobis-squared) from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ is the [sum](algebra-sums.llms.md#def-summation) over $i$ of the squared coordinate of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ along $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i$, divided by $\lambda_i$:
>
> $$\Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})^2
> = \sum_{i=1}^p\frac{\mathopen{}\left({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i}^{\top}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})\right)\mathclose{}^2}{\lambda_i}.
> \tag{14}$$

> **NOTE:**
>
> *Proof*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = {\mathbf{Q}}^{\top}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})$, whose $i$th entry is $y_i = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i}^{\top}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})$. By [Theorem 4 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-pd-inverse), ${\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} = \mathbf{Q}{\mathopen{}\left(\mathbf{\Lambda}\right)\mathclose{}}^{-1}{\mathbf{Q}}^{\top}$, with every $\lambda_i > 0$. So:
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})^2
> &= {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} {\mathopen{}\left(\mathbf{\Sigma}\right)\mathclose{}}^{-1} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})
> && \text{(}\href{#eq-mahalanobis-squared}{\text{Equation~5}}\text{)}
> \\
> &= {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top} \mathbf{Q}{\mathopen{}\left(\mathbf{\Lambda}\right)\mathclose{}}^{-1}{\mathbf{Q}}^{\top} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})
> && \text{(}\href{linear-algebra-definite-matrices.html#thm-pd-inverse}{\text{Theorem~4 in Definite Matrices}}\text{)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top} {\mathopen{}\left(\mathbf{\Lambda}\right)\mathclose{}}^{-1} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(} {(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})}^{\top}\mathbf{Q} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top} \text{)}
> \\
> &= \sum_{i=1}^p\frac{y_i^2}{\lambda_i}.
> && \text{(} {\mathopen{}\left(\mathbf{\Lambda}\right)\mathclose{}}^{-1} \text{ is diagonal)}
> \end{aligned}
> \tag{15}$$

> **NOTE:**
>
> *Remark 3* (The contours of the Mahalanobis distance are ellipses). In [Equation 14](#eq-mahalanobis-eigen), ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i}^{\top}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}})$ is the coordinate of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ along the [eigenvector](linear-algebra-decompositions.llms.md#def-eigenvector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i$. So the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) at [Mahalanobis distance](#def-mahalanobis) $\delta$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$ is an [ellipse](linear-algebra-vectors.llms.md#def-ellipse) ($p = 2$) or an ellipsoid ($p > 2$) centered at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}}$, with its axes along the eigenvectors of $\mathbf{\Sigma}$ and half-length $\delta\sqrt{\lambda_i}$ along $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i$. [Figure 1](#fig-mahalanobis-contours) draws these ellipses for one $\mathbf{\Sigma}$. For a [diagonal](linear-algebra-special-matrices.llms.md#def-diagonal-matrix) $\mathbf{\Sigma}$, the eigenvectors can be taken along the coordinate axes, and [Equation 14](#eq-mahalanobis-eigen) reduces to [Equation 7](#eq-mahalanobis-diagonal).

> **NOTE:**
>
> **Example 11 (Elliptical contours of the Mahalanobis distance)** Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\mu}}\vphantom{\mu}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ and $\mathbf{\Sigma} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ from [Example 6](#exm-mahalanobis). [Example 4 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#exm-spectral) gives its [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) $3$ and $1$, with [eigenvectors](linear-algebra-decompositions.llms.md#def-eigenvector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1 = \frac{1}{\sqrt{2}}(1, 1)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_2 = \frac{1}{\sqrt{2}}(1, -1)$. Then ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1 + x_2)/\sqrt{2}$ and ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_2}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1 - x_2)/\sqrt{2}$, so [Theorem 3](#thm-mahalanobis-eigen) gives
>
> $$\begin{aligned}
> \Delta_{\mathbf{\Sigma}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})^2
> &= \frac{\mathopen{}\left((x_1 + x_2)/\sqrt{2}\right)\mathclose{}^2}{3} + \frac{\mathopen{}\left((x_1 - x_2)/\sqrt{2}\right)\mathclose{}^2}{1}
> && \text{(}\href{#eq-mahalanobis-eigen}{\text{Equation~14}}\text{)}
> \\
> &= \frac{(x_1 + x_2)^2}{6} + \frac{(x_1 - x_2)^2}{2}.
> && \text{(square each numerator)}
> \end{aligned}
> \tag{16}$$
>
> The [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\sqrt{3}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1 = \sqrt{3/2}\,(1, 1)$ has $x_1 + x_2 = \sqrt{6}$ and $x_1 - x_2 = 0$, so its squared distance is $6/6 = 1$. The point $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_2$ has $x_1 + x_2 = 0$ and $x_1 - x_2 = \sqrt{2}$, so its squared distance is $2/2 = 1$. Both points are on the inner curve of [Figure 1](#fig-mahalanobis-contours), an [ellipse](linear-algebra-vectors.llms.md#def-ellipse) with half-length $\sqrt{3}$ along $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1$ and half-length $1$ along $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_2$, as [Remark 3](#rem-mahalanobis-eigen-notes) says. [Figure 5](#fig-mahalanobis-eigen-3d) draws the distance as a surface over the plane.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > mh3_entries <- c(2, 1, 1, 2)
> > mh3_covmat <- matrix(mh3_entries, nrow = 2)
> > mh3_inverse <- solve(mh3_covmat)
> > mh3_x1 <- seq(-3.5, 3.5, length.out = 101)
> > mh3_x2 <- seq(-3.5, 3.5, length.out = 101)
> > mh3_grid <- tidyr::expand_grid(x1 = mh3_x1, x2 = mh3_x2)
> > mh3_points <- as.matrix(mh3_grid)
> > mh3_quad <- (mh3_points %*% mh3_inverse) * mh3_points
> > mh3_sums <- rowSums(mh3_quad)
> > mh3_dist <- sqrt(mh3_sums)
> > mh3_n_x2 <- length(mh3_x2)
> > mh3_z <- matrix(mh3_dist, nrow = mh3_n_x2)
> >
> > # The points of the example: sqrt(3) q1 and q2, each at distance 1.
> > mh3_long <- sqrt(3 / 2)
> > mh3_short <- 1 / sqrt(2)
> > mh3_marks_x1 <- c(mh3_long, mh3_short)
> > mh3_marks_x2 <- c(mh3_long, -mh3_short)
> > mh3_marks_z <- c(1, 1)
> > mh3_marks <- tibble::tibble(
> >   x1 = mh3_marks_x1,
> >   x2 = mh3_marks_x2,
> >   z = mh3_marks_z
> > )
> > mh3_marker <- list(color = "black", size = 5)
> > mh3_contours_z <- list(
> >   show = TRUE,
> >   start = 1,
> >   end = 2,
> >   size = 1,
> >   color = "red"
> > )
> > mh3_contours <- list(z = mh3_contours_z)
> > mh3_stops <- c(0, 1)
> > mh3_cols <- c("#CCE0F0", "#0072B2")
> > mh3_scale <- list(mh3_stops, mh3_cols)
> > mh3_eye <- list(x = 1.6, y = -1.6, z = 0.9)
> > mh3_camera <- list(eye = mh3_eye)
> > mh3_xaxis <- list(title = "x1")
> > mh3_yaxis <- list(title = "x2")
> > mh3_zaxis <- list(title = "Mahalanobis distance")
> > mh3_scene <- list(
> >   xaxis = mh3_xaxis,
> >   yaxis = mh3_yaxis,
> >   zaxis = mh3_zaxis,
> >   camera = mh3_camera
> > )
> > mh3_widget <- plotly::plot_ly() |>
> >   plotly::add_surface(
> >     x = mh3_x1,
> >     y = mh3_x2,
> >     z = mh3_z,
> >     contours = mh3_contours,
> >     colorscale = mh3_scale,
> >     showscale = FALSE,
> >     opacity = 0.8
> >   ) |>
> >   plotly::add_markers(
> >     data = mh3_marks,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~z,
> >     showlegend = FALSE,
> >     marker = mh3_marker
> >   ) |>
> >   plotly::layout(scene = mh3_scene)
> > htmltools::div(
> >   role = "img",
> >   `aria-label` = fig_alt_mahal_surf,
> >   mh3_widget
> > )
> > ```
> >
> > Figure 5: The [Mahalanobis distance](#def-mahalanobis) is a surface over the plane, a cone whose horizontal slices are the [ellipses](linear-algebra-vectors.llms.md#def-ellipse) of [Figure 1](#fig-mahalanobis-contours). The red lines are the contours at $1$ and $2$, and the dots are the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\sqrt{3}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_2$ of [Example 11](#exm-mahalanobis-eigen) on the inner one.

> **NOTE:**
>
> **Corollary 2 (A positive definite matrix is a transpose product)** Let $\mathbf{A}$ be a $p \times p$ symmetric positive definite matrix ([Definition 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#def-positive-definite)). Then $\mathbf{A} = {\mathbf{W}}^{\top}\mathbf{W}$ for some invertible $p \times p$ matrix $\mathbf{W}$.

> **NOTE:**
>
> *Proof*. By the spectral theorem ([Theorem 1 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#thm-spectral)), $\mathbf{A} = \mathbf{Q}\mathbf{\Lambda}{\mathbf{Q}}^{\top}$ with $\mathbf{Q}$ orthogonal and $\mathbf{\Lambda}$ diagonal with the eigenvalues $\lambda_i$ of $\mathbf{A}$ on its diagonal. These are positive ([Theorem 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-definite-eigenvalues)), so $\mathbf{\Lambda}^{1/2}$, the diagonal matrix with entries $\sqrt{\lambda_i}$, is defined. Take $\mathbf{W} = \mathbf{\Lambda}^{1/2}{\mathbf{Q}}^{\top}$. Since $\mathbf{\Lambda}^{1/2}$ is diagonal, ${(\mathbf{\Lambda}^{1/2})}^{\top} = \mathbf{\Lambda}^{1/2}$, and
>
> $$\begin{aligned}
> {\mathbf{W}}^{\top}\mathbf{W} &= \mathbf{Q}\mathbf{\Lambda}^{1/2}\mathbf{\Lambda}^{1/2}{\mathbf{Q}}^{\top} \\
> &= \mathbf{Q}\mathbf{\Lambda}{\mathbf{Q}}^{\top} \\
> &= \mathbf{A}.
> \end{aligned}$$
>
> $\mathbf{W}$ is invertible, because ${\mathbf{Q}}^{\top}$ has inverse $\mathbf{Q}$ and $\mathbf{\Lambda}^{1/2}$ is diagonal with positive entries, so it has the diagonal inverse with entries $1/\sqrt{\lambda_i}$, and a product of invertible matrices is invertible ([Theorem 1 in Special Matrices, Quadratic Forms and Trace](linear-algebra-special-matrices.llms.md#thm-inverse-product)).

> **NOTE:**
>
> **Theorem 4 (A matrix-induced inner product is a dot product of transformed vectors)** Let $\mathbf{A}$ be a $p \times p$ symmetric positive definite matrix, and let $\mathbf{W}$ be any $p \times p$ matrix with $\mathbf{A} = {\mathbf{W}}^{\top}\mathbf{W}$. Then for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$, the $\mathbf{A}$-inner product ([Definition 1](#def-matrix-induced-inner-product)) satisfies
>
> $${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{A}} = (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \cdot (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}).$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{A}} &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} {\mathbf{W}}^{\top}\mathbf{W} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\\
> &= {(\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})}^{\top} (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \\
> &= (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \cdot (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}).
> \end{aligned}$$

# 5 $\mathbf{A}$-orthogonal vectors

> **NOTE:**
>
> **Definition 5 (**$\mathbf{A}$-orthogonal vectors) Let $\mathbf{A}$ be a $p \times p$ [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite). Two vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$ are $\mathbf{A}$-orthogonal if they are [orthogonal with respect to](linear-algebra-inner-products.llms.md#def-orthogonal-inner-product) the $\mathbf{A}$-inner product:
>
> $${{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}} = 0.
> \tag{17}$$

> **NOTE:**
>
> **Example 12 (**$\mathbf{A}$-orthogonal vectors that are not orthogonal) Take the [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite) $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ of [Example 1](#exm-matrix-induced-inner-product), and the vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, -2)$. Then
>
> $$\begin{aligned}
> {{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}}
> &= \begin{bmatrix} 1 & 0 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} 1 \\ -2 \end{bmatrix}
> && \text{(substitute the vectors and the matrix)}
> \\
> &= \begin{bmatrix} 1 & 0 \end{bmatrix} \begin{bmatrix} 2 \cdot 1 + 1 \cdot(-2) \\ 1 \cdot 1 + 2 \cdot(-2) \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= \begin{bmatrix} 1 & 0 \end{bmatrix} \begin{bmatrix} 0 \\ -3 \end{bmatrix}
> && \text{(multiply and add)}
> \\
> &= 1 \cdot 0 + 0 \cdot(-3)
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= 0,
> && \text{(multiply and add)}
> \end{aligned}
> \tag{18}$$
>
> so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are $\mathbf{A}$-orthogonal. They are not [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors), since
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= 1 \cdot 1 + 0 \cdot(-2)
> && \text{(definition of the dot product)}
> \\
> &= 1
> && \text{(multiply and add)}
> \\
> &\ne 0.
> \end{aligned}
> \tag{19}$$

> **NOTE:**
>
> **Example 13 (Orthogonal vectors that are not** $\mathbf{A}$-orthogonal) Take $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ of [Example 12](#exm-a-orthogonal), and the [standard basis vectors](linear-algebra-vectors.llms.md#def-indicator-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (0, 1)$. They are [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors), because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= 1 \cdot 0 + 0 \cdot 1 = 0$. They are not $\mathbf{A}$-orthogonal, since
>
> $$\begin{aligned}
> {{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}}
> &= \begin{bmatrix} 1 & 0 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} \begin{bmatrix} 0 \\ 1 \end{bmatrix}
> && \text{(substitute the vectors and the matrix)}
> \\
> &= \begin{bmatrix} 1 & 0 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &= 1
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~8 in Matrix Multiplication}}\text{)}
> \\
> &\ne 0.
> \end{aligned}
> \tag{20}$$
>
> The [off-diagonal entry](linear-algebra-matrix-multiplication.llms.md#def-off-diagonal-entry) $A_{12} = 1$ couples the two coordinate [directions](vector-calculus-gradients.llms.md#def-direction), so the coordinate axes are not $\mathbf{A}$-orthogonal.

> **NOTE:**
>
> **Corollary 3 (**$\mathbf{A}$-orthogonal vectors are at a right angle after whitening) Let $\mathbf{A}$ be a $p \times p$ [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) [positive definite matrix](linear-algebra-definite-matrices.llms.md#def-positive-definite), let $\mathbf{W}$ be a $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with $\mathbf{A} = {\mathbf{W}}^{\top} \mathbf{W}$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$ be nonzero. Then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are $\mathbf{A}$-orthogonal exactly when the [angle between](linear-algebra-inner-products.llms.md#def-angle) $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is a right angle:
>
> $${{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}} = 0
> \quad\Longleftrightarrow\quad
> \arccos\mathopen{}\left({\operatorname{cossim}\mathopen{}\left(\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}}\right)\mathclose{} = \frac{\pi}{2}.
> \tag{21}$$

> **NOTE:**
>
> *Proof*. Since $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, the transformed vector $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is nonzero, because
>
> $$\begin{aligned}
> (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \cdot (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathbf{A}}
> && \text{(}\href{#thm-whitening-inner-product}{\text{Theorem~4}}\text{)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(}\href{#def-matrix-induced-inner-product}{\text{Definition~1}}\text{)}
> \\
> &> 0.
> && \text{(}\href{linear-algebra-definite-matrices.html#def-positive-definite}{\text{Definition~2 in Definite Matrices}}\text{, since } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\text{)}
> \end{aligned}
> \tag{22}$$
>
> The same steps show that $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is nonzero. The [bilinear form](linear-algebra-special-matrices.llms.md#def-bilinear-form) of $\mathbf{A}$ is a [dot product](linear-algebra-vectors.llms.md#def-dot-product) of the transformed vectors:
>
> $$\begin{aligned}
> {{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}}
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{A}}
> && \text{(}\href{#def-matrix-induced-inner-product}{\text{Definition~1}}\text{)}
> \\
> &= (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \cdot (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}).
> && \text{(}\href{#thm-whitening-inner-product}{\text{Theorem~4}}\text{)}
> \end{aligned}
> \tag{23}$$
>
> So ${{B_{\mathbf{A}}}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}} = 0$ exactly when $(\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \cdot (\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 0$. By the [corollary that a right angle means orthogonal](linear-algebra-inner-products.llms.md#cor-right-angle-orthogonal), applied to the nonzero vectors $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, their dot product is zero exactly when their angle is $\pi/2$.

> **NOTE:**
>
> **Example 14 (A right angle after whitening, but not before)** Take $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, -2)$, which are $\mathbf{A}$-orthogonal by [Example 12](#exm-a-orthogonal). The matrix
>
> $$\mathbf{W} = \begin{bmatrix} \sqrt{2} & 1/\sqrt{2} \\ 0 & \sqrt{3/2} \end{bmatrix}
> \tag{24}$$
>
> satisfies ${\mathbf{W}}^{\top} \mathbf{W} = \mathbf{A}$:
>
> $$\begin{aligned}
> {\mathbf{W}}^{\top} \mathbf{W}
> &= \begin{bmatrix} \sqrt{2} & 0 \\ 1/\sqrt{2} & \sqrt{3/2} \end{bmatrix} \begin{bmatrix} \sqrt{2} & 1/\sqrt{2} \\ 0 & \sqrt{3/2} \end{bmatrix}
> && \text{(transpose } \mathbf{W} \text{)}
> \\
> &= \begin{bmatrix} 2 & 1 \\ 1 & 1/2 + 3/2 \end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}.
> && \text{(add)}
> \end{aligned}
> \tag{25}$$
>
> The transformed vectors are
>
> $$\begin{aligned}
> \mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}&= (\sqrt{2}, 0),
> \\
> \mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}&= (\sqrt{2} - 2/\sqrt{2}, -2\sqrt{3/2})
> \\
> &= (0, -\sqrt{6}).
> \end{aligned}
> \tag{26}$$
>
> The vector $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ lies on the first coordinate axis, and $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ lies on the second, so the [angle between](linear-algebra-inner-products.llms.md#def-angle) them is $\pi/2$, as [Corollary 3](#cor-a-orthogonal-right-angle) says. The angle $\theta$ between $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ themselves is not a right angle:
>
> $$\begin{aligned}
> \cos\theta
> &= \frac{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}}
> && \text{(cosine similarity)}
> \\
> &= \frac{1}{1 \cdot\sqrt{5}}
> && \text{(}\href{#exm-a-orthogonal}{\text{Example~12}}\text{, and } \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = \sqrt{1 + 4} \text{)}
> \\
> &= \frac{1}{\sqrt{5}},
> && \text{(multiply)}
> \end{aligned}
> \tag{27}$$
>
> so $\theta= \arccos(1/\sqrt{5})$. This [angle](linear-algebra-inner-products.llms.md#def-angle) is about $1.11$ [radians](algebra-trigonometry.llms.md#def-radian), or about $63$ degrees.

> **NOTE:**
>
> *Remark 4* ($\mathbf{A}$-orthogonal means a right angle in the $\mathbf{A}$-inner product, not in the Euclidean one). By [Corollary 3](#cor-a-orthogonal-right-angle), nonzero $\mathbf{A}$-orthogonal vectors are at a right [angle](linear-algebra-inner-products.llms.md#def-angle) in the geometry of the $\mathbf{A}$-inner product, which is the Euclidean geometry of the whitened vectors $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$. The [angle between](linear-algebra-inner-products.llms.md#def-angle) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ themselves need not be a right angle: in [Example 14](#exm-a-orthogonal-right-angle) it is about $1.11$ [radians](algebra-trigonometry.llms.md#def-radian). When $\mathbf{A}$ is the [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix), the two geometries agree, and $\mathbf{A}$-orthogonal means [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors).

> **NOTE:**
>
> *Remark 5* (Inner product spaces in machine learning). In machine learning and statistics, choosing or learning an inner product space tailors geometric notions of distance, angle, and projection to the structure of the data:
>
> 1.  **Mahalanobis metric and whitening**: Standard Euclidean distance treats all coordinate axes identically, ignoring feature correlations and variance differences. If data features have a symmetric positive definite covariance matrix $\mathbf{\Sigma}$ ([Definition 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#def-positive-definite)), the precision matrix $\mathbf{A} = \mathbf{\Sigma}^{-1}$ ([Theorem 4 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-pd-inverse)) defines the Mahalanobis inner product ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathbf{\Sigma}^{-1}} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathbf{\Sigma}^{-1} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$. The induced distance $d_{\mathbf{\Sigma}^{-1}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \sqrt{{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})}^{\top}\mathbf{\Sigma}^{-1}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})}$ measures statistical distance normalized by variance along each principal direction. Factoring $\mathbf{\Sigma}^{-1} = {\mathbf{W}}^{\top}\mathbf{W}$ (via Cholesky or spectral decomposition, [Corollary 2](#cor-pd-transpose-product)), this inner product is the Euclidean dot product of the whitened vectors $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathbf{W}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ ([Theorem 4](#thm-whitening-inner-product)).
>
> 2.  **The kernel trick and reproducing kernel Hilbert spaces (RKHS)**: Algorithms such as support vector machines (SVMs), kernel ridge regression, and Gaussian processes depend on training vectors solely through pairwise inner products ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_j\right\rangle\mathclose{}}$. By mapping data into a higher- or infinite-dimensional inner product space via a feature map $D: \mathbb{R}^p \to \mathcal{H}$, the kernel trick replaces the computation of $D(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i)$ with an evaluation of a positive definite kernel function: $$k(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_j) \stackrel{\text{def}}{=}{\mathopen{}\left\langle D(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i), D(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_j)\right\rangle\mathclose{}}_{\mathcal{H}}.$$ Mercer’s theorem guarantees that every symmetric positive definite kernel function implicitly defines a valid inner product space $\mathcal{H}$ (a reproducing kernel Hilbert space) without requiring explicit coordinate representations.
>
> 3.  **Embeddings and cosine similarity**: In natural language processing and recommendation systems, data items are embedded as vectors in high-dimensional representations. The angle between embeddings captures semantic similarity through cosine similarity ([Definition 18 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#def-cosine-similarity-inner-product-space)): $$\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \frac{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}}.$$ When embedding vectors are normalized to unit Euclidean norm ($\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = 1$ and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = 1$), cosine similarity equals the inner product ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}$ ([Corollary 3 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#cor-cosine-similarity-unit-vectors)). Similarly, the self-attention mechanism in Transformers computes query-key alignment scores through scaled inner products $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{k}}\vphantom{k}} / \sqrt{d_k}$.
>
> 4.  **Weighted and generalized least squares**: In linear regression $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\approx \mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$, when observation errors have unequal variances or known correlations with positive definite covariance matrix $\mathbf{\Omega}$, ordinary least squares is inefficient. Generalized least squares minimizes the [matrix-induced norm](#def-matrix-induced-norm) of the residual, with $\mathbf{W} = \mathbf{\Omega}^{-1}$: $$\min_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}} \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}\right\rVert\mathclose{}_{\mathbf{W}}^2 = \min_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}} {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}\right\rangle\mathclose{}}_{\mathbf{W}}.$$

# Definitions on this page

- [Definition 1 (Matrix-induced inner product (](#def-matrix-induced-inner-product)$\mathbf{A}$-inner product))
- [Definition 2 (Matrix-induced norm,](#def-matrix-induced-norm) $\mathbf{A}$-norm)
- [Definition 3 (Mahalanobis distance)](#def-mahalanobis)
- [Definition 4 (Squared Mahalanobis distance)](#def-mahalanobis-squared)
- [Definition 5 (](#def-a-orthogonal)$\mathbf{A}$-orthogonal vectors)

Back to top

## References

\[1\]

Wikipedia contributors, “Mahalanobis distance — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Mahalanobis_distance>
