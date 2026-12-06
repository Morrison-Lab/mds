# Angles and Cosine Similarity

Code

Published

Last modified: 2026-12-05 15:24:47 (PST)

# 1 Angles and cosine similarity

> **NOTE:**
>
> **Definition 1 (Cosine similarity)** The **cosine similarity** [\[1\]](#ref-wikipedia_cosine_similarity) between two nonzero vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$ is their dot product divided by the product of their lengths:
>
> $$\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\frac{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}}.$$

> **NOTE:**
>
> **Example 1 (Cosine similarity of parallel, orthogonal, and arbitrary vectors)** For vectors in $\mathbb{R}^2$:
>
> - Parallel vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (2, 4)$:
>
>   $$\begin{aligned}
>   \operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= \frac{2 + 8}{\sqrt{5}\,\sqrt{20}} \\
>   &= \frac{10}{10} \\
>   &= 1.
>   \end{aligned}$$
>
> - Orthogonal vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (-2, 1)$:
>
>   $$\begin{aligned}
>   \operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= \frac{-2 + 2}{\sqrt{5}\,\sqrt{5}} \\
>   &= \frac{0}{5} \\
>   &= 0.
>   \end{aligned}$$
>
> - Arbitrary vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, 1)$:
>
>   $$\begin{aligned}
>   \operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= \frac{1 \cdot 1 + 0 \cdot 1}{1 \cdot\sqrt{2}} \\
>   &= \frac{1}{\sqrt{2}}.
>   \end{aligned}$$
>
> When both vectors have unit Euclidean norm ($\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = 1$ and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = 1$), cosine similarity equals their inner product: $\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}$.

> **NOTE:**
>
> **Definition 2 (Angle between two vectors)** The **angle** between two nonzero vectors, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$, is
>
> $$\theta\stackrel{\text{def}}{=}\arccos\mathopen{}\left(\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})\right)\mathclose{}.$$
>
> In words, the angle is the [arccosine](algebra-trigonometry.llms.md#def-arccosine) of the [cosine similarity](#def-cosine-similarity) of the two vectors.

> **NOTE:**
>
> *Remark 1* (Why the angle is well defined). The [cosine similarity](#def-cosine-similarity) is defined, because both vectors are nonzero ([Theorem 1 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#thm-norm-properties)). By [Theorem 3 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#thm-cauchy-schwarz), it lies in the [closed interval](https://morrison-lab.github.io/mcs/sets.html#def-closed-interval) $[-1, 1]$, which is where the [arccosine](algebra-trigonometry.llms.md#def-arccosine), $\arccos$, is defined. So the angle $\theta$ lies in $[0, \pi]$, with [cosine](algebra-trigonometry.llms.md#def-cosine-sine) $\cos\theta= \operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$.

> **NOTE:**
>
> **Corollary 1 (A right angle means orthogonal)** For nonzero vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$ with angle $\theta$ ([Definition 2](#def-angle)),
>
> $$\theta= \frac{\pi}{2}
> \quad\Longleftrightarrow\quad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = 0,$$
>
> so for nonzero vectors, orthogonal ([Definition 22 in Vectors](linear-algebra-vectors.llms.md#def-orthogonal-vectors)) means at a right angle.

> **NOTE:**
>
> *Proof*. Since $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} > 0$ ([Theorem 1 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#thm-norm-properties)), $\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 0$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = 0$ ([Definition 1](#def-cosine-similarity)), so $\cos\theta= 0$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = 0$ ([Remark 1](#rem-angle-well-defined)). On $[0, \pi]$, $\cos$ vanishes only at $\pi/2$.

> **NOTE:**
>
> **Example 2 (Some angles in the plane)**  
>
> - $(1, 0)$ and $(1, 1)$: $\cos\theta= \frac{1}{1 \cdot\sqrt{2}}$, so $\theta= \pi/4$.
>
> - $(1, 2)$ and $(-2, 1)$:
>
>   $$\begin{aligned}
>   \cos\theta&= \frac{-2 + 2}{\sqrt{5}\,\sqrt{5}} \\
>   &= 0,
>   \end{aligned}$$
>
>   so $\theta= \pi/2$.
>
> - $(1, 0)$ and $(-3, 0)$:
>
>   $$\begin{aligned}
>   \cos\theta&= \frac{-3}{1 \cdot 3} \\
>   &= -1,
>   \end{aligned}$$
>
>   so $\theta= \pi$.
>
> - $(1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$: there is no angle, because the ratio would divide by $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\right\rVert\mathclose{} = 0$.

> **NOTE:**
>
> *Remark 2* (The zero vector is orthogonal to every vector but has no angle). Every entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is $0$, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= 0$ for every vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of the same length. So $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors) to every vector, itself included. But [Definition 2](#def-angle) needs both vectors to be nonzero, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ has no [angle](#def-angle) with any vector, as the last case of [Example 2](#exm-angle) shows. So [Corollary 1](#cor-right-angle-orthogonal) needs its hypothesis that the vectors are nonzero: orthogonality alone does not give a right angle.

# 2 The sign of an inner product

> **NOTE:**
>
> **Theorem 1 (The sign of the inner product)** For nonzero $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$ with [angle](#def-angle) $\theta\in [0, \pi]$ between them,
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2 \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_2 \cos\theta,$$
>
> so:
>
> - $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} > 0$ when the vectors point broadly in the same [direction](vector-calculus-gradients.llms.md#def-direction) ($\theta< \pi/2$).
> - $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = 0$ exactly when the vectors are [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors) ($\theta= \pi/2$).
> - $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} < 0$ when the vectors point broadly in opposing directions ($\theta> \pi/2$).

> **NOTE:**
>
> *Proof*. By the definition of the [angle](#def-angle), $\cos\theta$ is the [cosine similarity](#def-cosine-similarity) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} / (\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2 \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_2)$, which gives the displayed equation. Both vectors are nonzero, so their [norms](linear-algebra-inner-products.llms.md#def-norm) are positive, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ has the sign of $\cos\theta$. On $[0, \pi]$, the [cosine](algebra-trigonometry.llms.md#def-cosine-sine) is positive for $\theta< \pi/2$, zero at $\pi/2$ and negative for $\theta> \pi/2$.

> **NOTE:**
>
> **Example 3 (The sign of the inner product in the plane)**  
>
> - $(1, 0)$ and $(1, 1)$ have [inner product](linear-algebra-inner-products.llms.md#def-inner-product) $1 > 0$ and [angle](#def-angle) $\pi/4 < \pi/2$.
> - $(1, 2)$ and $(-2, 1)$ have inner product $-2 + 2 = 0$ and angle $\pi/2$.
> - $(1, 0)$ and $(-3, 0)$ have inner product $-3 < 0$ and angle $\pi > \pi/2$.
>
> These are the pairs of [Example 2](#exm-angle).

> **NOTE:**
>
> *Remark 3* (An affine function as a projection). By [the sign of the inner product](#thm-inner-product-sign), evaluating an [affine function](linear-algebra-linear-maps.llms.md#def-affine-map) ${h\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}$ is a scaled reading of the [projection](linear-algebra-direct-sums.llms.md#def-projection) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ along the parameter [direction](vector-calculus-gradients.llms.md#def-direction) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$, offset by the [intercept term](linear-algebra-linear-maps.llms.md#def-affine-offset) $\beta_{0}$.

> **NOTE:**
>
> *Remark 4* (How the two angles relate). For nonzero vectors in the plane, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, the [angle between the vectors](#def-angle) is the [angle on the unit circle](algebra-trigonometry.llms.md#def-angle-unit-circle) between the points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} / \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} / \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}$. The [cosine similarity](#def-cosine-similarity) of the vectors is the [dot product](linear-algebra-vectors.llms.md#def-dot-product) of these points. Rotating the plane puts the first point at $(1, 0)$, with no change to the distance between the points along the circle or to their dot product. For the angle on the unit circle, $\theta$, the second point is then $(\cos\theta, \pm\sin\theta)$, so the dot product of the points is $\cos\theta$. Applying $\arccos$ to it returns $\theta$, which lies in $[0, \pi]$.

# 3 Cosine similarity in inner product spaces

> **NOTE:**
>
> **Definition 3 (Cosine similarity in an inner product space)** In a general real inner product space ([Definition 6 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#def-inner-product-space)) with inner product ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ and [induced norm](linear-algebra-inner-products.llms.md#def-induced-norm) $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{}$, the **cosine similarity** is
>
> $$\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\frac{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}}.$$

> **NOTE:**
>
> **Corollary 2 (Cosine similarity of unit vectors is their inner product)** In a real inner product space ([Definition 6 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#def-inner-product-space)), for all vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ with $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = 1$,
>
> $$\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}.$$

> **NOTE:**
>
> *Proof*. Both norms in the denominator of [Definition 3](#def-cosine-similarity-inner-product-space) equal $1$, so
>
> $$\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \frac{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}}{1 \cdot 1} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}.$$

# 4 Correlation as cosine similarity

> **NOTE:**
>
> **Theorem 2 (Pearson correlation is the cosine similarity of the centered vectors)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^n$ be two vectors that are not constant, with means $\bar{x} = \frac{1}{n}\sum_{i=1}^nx_i$ and $\bar{y} = \frac{1}{n}\sum_{i=1}^ny_i$. Write ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \bar{x}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$ and ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \bar{y}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$ for the **centered** vectors, whose means are zero. Then the [Pearson correlation coefficient](https://morrison-lab.github.io/sds/exploratory-descriptive.html#def-pearson-r) $r$ of the $n$ pairs $(x_i, y_i)$ is the cosine similarity ([Definition 1](#def-cosine-similarity)) of the centered vectors:
>
> $$r = \operatorname{cossim}({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}, {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}}).$$

> **NOTE:**
>
> *Proof*. Entry $i$ of ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}$ is $x_i - \bar{x}$, and entry $i$ of ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}}$ is $y_i - \bar{y}$. Neither centered vector is zero, because neither $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ nor $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is constant, so the cosine similarity is defined. The three pieces of the cosine similarity are
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}} \cdot {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}} &= \sum_{i=1}^n(x_i - \bar{x})(y_i - \bar{y}), \\
> \mathopen{}\left\lVert{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}\right\rVert\mathclose{} &= \sqrt{\sum_{i=1}^n(x_i - \bar{x})^2}, \\
> \mathopen{}\left\lVert{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}}\right\rVert\mathclose{} &= \sqrt{\sum_{i=1}^n(y_i - \bar{y})^2},
> \end{aligned}$$
>
> by the definitions of the dot product and the Euclidean norm. Dividing the first by the product of the other two gives the formula for $r$.

> **NOTE:**
>
> **Example 4 (Centering changes the cosine similarity)** Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2, 3)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, 3, 2)$. Their means are $\bar{x} = \bar{y} = 2$, so ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}} = (-1, 0, 1)$ and ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}} = (-1, 1, 0)$. Then
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}} \cdot {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}} &= 1 + 0 + 0 = 1, \\
> \mathopen{}\left\lVert{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}\right\rVert\mathclose{} &= \mathopen{}\left\lVert{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}}\right\rVert\mathclose{} = \sqrt{2},
> \end{aligned}$$
>
> so $r = \operatorname{cossim}({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}, {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}}) = 1 / 2$.
>
> Without centering, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= 1 + 6 + 6 = 13$ and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = \sqrt{14}$, so $\operatorname{cossim}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 13 / 14$. The uncentered value is close to $1$ mostly because both vectors have positive entries and the same mean, not because they move together.

> **NOTE:**
>
> **Corollary 3 (Pearson correlation is the cosine of the angle between the centered vectors)** For the two data vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^n$ of [Theorem 2](#thm-pearson-cosine-centered), the centered vectors ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}$, ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}}$ are nonzero, so they have an [angle](#def-angle) $\theta$. The [Pearson correlation coefficient](https://morrison-lab.github.io/sds/exploratory-descriptive.html#def-pearson-r) $r$ satisfies
>
> $$r = \cos\theta.$$

> **NOTE:**
>
> *Proof*. By [Theorem 2](#thm-pearson-cosine-centered), $r = \operatorname{cossim}({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}, {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}})$. By [Definition 2](#def-angle), $\theta= \arccos\mathopen{}\left(\operatorname{cossim}({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}, {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}})\right)\mathclose{}$, so $\cos\theta= \operatorname{cossim}({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}}, {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}})$ ([Remark 1](#rem-angle-well-defined)).

> **NOTE:**
>
> **Example 5 (A correlation of one half is an angle of sixty degrees)** In [Example 4](#exm-pearson-cosine-centered), the correlation is $r = 1/2$, for the data vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2, 3)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, 3, 2)$. By [Corollary 3](#cor-pearson-angle), the [angle](#def-angle) $\theta$ between the centered vectors ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{c}} = (-1, 0, 1)$, ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\mathrm{c}} = (-1, 1, 0)$ satisfies
>
> $$\cos\theta= \frac{1}{2},$$
>
> so the angle is $\theta= \pi/3$.

# Definitions on this page

- [Definition 1 (Cosine similarity)](#def-cosine-similarity)
- [Definition 2 (Angle between two vectors)](#def-angle)
- [Definition 3 (Cosine similarity in an inner product space)](#def-cosine-similarity-inner-product-space)

Back to top

## References

\[1\]

Wikipedia contributors, “Cosine similarity — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Cosine_similarity>
