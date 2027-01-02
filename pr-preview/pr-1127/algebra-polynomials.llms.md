# Polynomials, Affine Functions and Series

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-01 16:39:36 (PST)

# 1 Polynomials

> **NOTE:**
>
> **Exercise 1 (Reading a polynomial)** Let $f(x) = 3x^4 - x + 7$.
>
> 1.  Write $f$ in the form $a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0$, listing every coefficient $a_4, a_3, a_2, a_1, a_0$.
> 2.  What is the degree of $f$, and what is its leading coefficient?

> **NOTE:**
>
> *Solution 1*.
>
> 1.  $f(x) = 3x^4 + 0 \cdot x^3 + 0 \cdot x^2 + (-1) \cdot x + 7$, so $a_4 = 3$, $a_3 = 0$, $a_2 = 0$, $a_1 = -1$, and $a_0 = 7$. Powers of $x$ that do not appear have coefficient $0$.
>
> 2.  The highest power with a nonzero coefficient is $x^4$, so the degree is $4$ and the leading coefficient is $a_4 = 3$.

> **NOTE:**
>
> **Definition 1 (Constant function)** A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : A \to B$ is **constant** if there is some $c \in B$ with $f(x) = c$ for all $x \in A$.

> **NOTE:**
>
> **Example 1 (Constant and non-constant functions)**
>
> - $f(x) = 7$ on $\mathbb{R}$ is constant, with $c = 7$.
> - $f(x) = x^2$ on $\mathbb{R}$ is not constant: $f(0) = 0$ but $f(1) = 1$.

> **NOTE:**
>
> **Definition 2 (Polynomial)** A **polynomial** (in one variable $x$) [\[1\]](#ref-wikipedia_polynomial) is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : \mathbb{R}\to \mathbb{R}$ that can be written as $$f(x) = a_n x^n + a_{n-1} x^{n-1} + \cdots + a_1 x + a_0$$ for some integer $n \ge 0$ and constants $a_0, a_1, \ldots, a_n \in \mathbb{R}$ with $a_n \ne 0$. The [terms](algebra-sums.llms.md#def-term) of $f$ are $a_n x^n, \ldots, a_1 x, a_0$.

> **NOTE:**
>
> *Remark 1* (Constant and zero polynomials). A [constant function](#def-constant-function) $f(x) = 7$ is a polynomial with $n = 0$ and $a_0 = 7$. The requirement $a_n \ne 0$ means this definition covers nonzero polynomials only: the zero function $f(x) = 0$ is excluded here, because it has no nonzero coefficient to serve as $a_n$.

> **NOTE:**
>
> **Definition 3 (Coefficients of a polynomial)** The constants $a_0, a_1, \ldots, a_n$ of a polynomial $f$ ([Definition 2](#def-polynomial)) are the **coefficients** of $f$, with $a_k$ the coefficient of $x^k$.

> **NOTE:**
>
> **Definition 4 (Degree of a polynomial)** Let $f(x) = a_n x^n + \cdots + a_1 x + a_0$ be a [polynomial](#def-polynomial) with $a_n \ne 0$. The integer $n$ is the **degree** of $f$.

> **NOTE:**
>
> **Example 2 (Degrees of some polynomials)**
>
> - $f(x) = 4x$ has degree $1$.
> - $f(x) = 5 - 2x^2 + x^3$ has degree $3$: the degree is the highest power with a nonzero coefficient, not the power in the first term written.
> - A [constant](#def-constant-function) polynomial $f(x) = 7$ has degree $0$.

> **NOTE:**
>
> **Definition 5 (Leading coefficient)** Let $f(x) = a_n x^n + \cdots + a_1 x + a_0$ be a [polynomial](#def-polynomial) of [degree](#def-polynomial-degree) $n$. The constant $a_n$ is the **leading coefficient** of $f$.

> **NOTE:**
>
> **Example 3 (Leading coefficients)**
>
> - $f(x) = 5 - 2x^2 + x^3$ has degree $3$, so its leading coefficient is $a_3 = 1$, not the $5$ written first.
> - $f(x) = 3 - x^2$ has leading coefficient $a_2 = -1$.

> **NOTE:**
>
> **Definition 6 (Quadratic polynomial)** A [polynomial](#def-polynomial) of [degree](#def-polynomial-degree) $2$, $f(x) = a_2 x^2 + a_1 x + a_0$ with $a_2 \ne 0$, is a **quadratic** [\[2\]](#ref-wikipedia_quadratic_function) polynomial.

> **NOTE:**
>
> **Definition 7 (Cubic polynomial)** A [polynomial](#def-polynomial) of [degree](#def-polynomial-degree) $3$ is a **cubic** polynomial.

> **NOTE:**
>
> **Example 4 (Quadratic and cubic polynomials)**
>
> - $$\begin{aligned}
>   f(x) &= (x - 2)^2 \\
>   &= x^2 - 4x + 4
>   \end{aligned}$$
>
>   is quadratic, by [Remark 1 in Sums, Products and Quotients](algebra-sums.llms.md#rem-square-of-a-difference) with $a = x$ and $b = 2$.
>
> - $f(x) = x^3 - 3x$ is cubic.
>
> - $f(x) = 4x + 1$ is neither: it has degree $1$.

> **NOTE:**
>
> **Definition 8 (Parabola)** A **parabola** [\[3\]](#ref-wikipedia_parabola) is the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of a quadratic polynomial ([Definition 6](#def-quadratic-polynomial)).

> **NOTE:**
>
> **Example 5 (The parabola** $y = x^2$) The graph of $f(x) = x^2$ is a parabola. It contains the points $(-1, 1)$, $(0, 0)$ and $(2, 4)$, and its lowest point is $(0, 0)$, since $x^2 \ge 0$ for every $x$.

> **NOTE:**
>
> **Definition 9 (Monomial (power product))** A **monomial**, also called a **power product** [\[4\]](#ref-wikipedia_monomial), in the variables $x_1, \ldots, x_p$ is an [expression](https://morrison-lab.github.io/mcs/expressions-algorithms.html#def-expression)
>
> $$x_1^{a_1} x_2^{a_2} \cdots x_p^{a_p}
> \tag{1}$$
>
> that multiplies [powers](algebra-basics.llms.md#def-power) of those variables, whose [exponents](algebra-basics.llms.md#def-power-exponent) $a_1, \ldots, a_p$ are nonnegative [integers](https://morrison-lab.github.io/mcs/number-systems.html#def-integers).
>
> Each $a_j = 0$ contributes the factor $x_j^0 = 1$ ([zero exponent](algebra-basics.llms.md#def-power-integer)).

> **NOTE:**
>
> **Example 6 (Which expressions are monomials)** Take the four variables $x_1, x_2, x_3, x_4$.
>
> - $x_1^3 x_4$ is a [monomial](#def-monomial), with [exponents](algebra-basics.llms.md#def-power-exponent) $(a_1, a_2, a_3, a_4) = (3, 0, 0, 1)$.
> - The [constant](#def-constant-function) $1$ is the monomial whose exponents are all $0$.
> - $x_1 / x_2 = x_1 x_2^{-1}$ is not a monomial, because the [exponent](algebra-basics.llms.md#def-power-exponent) of $x_2$ is negative.
> - $\sqrt{x_3} = x_3^{1/2}$ is not a monomial, because its exponent is not an [integer](https://morrison-lab.github.io/mcs/number-systems.html#def-integers).
> - $x_1 + x_4$ is not a monomial: it adds two monomials rather than multiplying [powers](algebra-basics.llms.md#def-power).

> **NOTE:**
>
> **Definition 10 (Degree of a monomial)** The **degree** of the [monomial](#def-monomial) $x_1^{a_1} x_2^{a_2} \cdots x_p^{a_p}$ is the [sum](algebra-sums.llms.md#def-summation) of its [exponents](algebra-basics.llms.md#def-power-exponent), $a_1 + a_2 + \cdots + a_p$ [\[4\]](#ref-wikipedia_monomial).

> **NOTE:**
>
> **Example 7 (Degrees of some monomials)**
>
> - $x_1^3 x_4$ has [degree](#def-monomial-degree) $3 + 1 = 4$.
> - $x_2^2 x_3^5$ has degree $2 + 5 = 7$.
> - The [constant](#def-constant-function) [monomial](#def-monomial) $1$ has degree $0$.
> - With one variable, the monomial $x^n$ has degree $n$, which is the [degree](#def-polynomial-degree) of the one-term [polynomial](#def-polynomial) $f(x) = x^n$.

# 2 Expanding and factoring

> **NOTE:**
>
> **Exercise 2 (The area of a rectangle in four pieces)** A rectangle has width $x+ 3$ and height $x+ 2$, where $x> 0$.
>
> Express its area as a [sum](algebra-sums.llms.md#def-summation) with no parentheses.

> **NOTE:**
>
> *Solution 2*.
>
> The area of the rectangle in [Exercise 2](#exr-expand-product) is its width times its height:
>
> $$\begin{aligned}
> (x+ 3)(x+ 2)
> &= x^2 + 2 x+ 3 x+ 6
> && \text{(product of two sums)}
> \\
> &= x^2 + 5 x+ 6
> && \text{(combine like terms)}
> \end{aligned}
> \tag{2}$$
>
> The first step is [Theorem 9 in Sums, Products and Quotients](algebra-sums.llms.md#thm-product-of-sums).

> **NOTE:**
>
> **Definition 11 (Expanding a product)**
>
> **Expanding a product** is rewriting it as a [sum](algebra-sums.llms.md#def-summation), by applying the [distributive law](algebra-sums.llms.md#def-distributive) until no sum is left in parentheses [\[5\]](#ref-wikipedia_polynomial_expansion), [\[6\]](#ref-wiktionary_expand).

> **NOTE:**
>
> **Example 8 (Expanding** $(x+ 3)(x+ 2)$) [Equation 2](#eq-expand-product) [expands the product](#def-expand-product) $(x+ 3)(x+ 2)$ into $x^2 + 5 x+ 6$. [Figure 1](#fig-expand-product) cuts the rectangle of [Exercise 2](#exr-expand-product) into one piece for each term in the first step.
>
> Show code
>
> ``` downlit
> pieces <- tibble::tribble(
>   ~left, ~right, ~bottom, ~top, ~area,
>   0, 4, 0, 4, "x^2",
>   4, 7, 0, 4, "3 * x",
>   0, 4, 4, 6, "2 * x",
>   4, 7, 4, 6, "6"
> ) |>
>   dplyr::mutate(
>     middle_x = (left + right) / 2,
>     middle_y = (bottom + top) / 2
>   ) |>
>   labelled::set_variable_labels(middle_x = "Width", middle_y = "Height")
>
> width_middles <- c(2, 5.5)
> width_names <- c("x", "3")
> height_middles <- c(2, 5)
> height_names <- c("x", "2")
>
> pieces |>
>   ggplot2::ggplot() +
>   ggplot2::aes(xmin = left, xmax = right, ymin = bottom, ymax = top) +
>   ggplot2::geom_rect(
>     ggplot2::aes(fill = area),
>     colour = "black",
>     alpha = 0.4,
>     show.legend = FALSE
>   ) +
>   ggplot2::geom_text(
>     ggplot2::aes(x = middle_x, y = middle_y, label = area),
>     parse = TRUE,
>     size = 5
>   ) +
>   ggplot2::scale_x_continuous(
>     breaks = width_middles, # check-unexplained-choices: allow
>     labels = width_names
>   ) +
>   ggplot2::scale_y_continuous(
>     breaks = height_middles, # check-unexplained-choices: allow
>     labels = height_names
>   ) +
>   ggplot2::coord_fixed()
> ```
>
> > **NOTE:**
> >
> > [![A rectangle cut by one vertical and one horizontal line into four pieces. The bottom left piece is a square of side x, labeled x². The bottom right piece has width 3 and height x, labeled 3x. The top left piece has width x and height 2, labeled 2x. The top right piece has width 3 and height 2, labeled 6.](algebra-polynomials_files/figure-html/fig-expand-product-1.png)](algebra-polynomials_files/figure-html/fig-expand-product-1.png "Figure 1: A rectangle of width x + 3 and height x + 2, cut into pieces of area x², 3x, 2x, and 6")
> >
> > Figure 1: A rectangle of width x + 3 and height x + 2, cut into pieces of area x², 3x, 2x, and 6

> **NOTE:**
>
> **Exercise 3 (Finding the zeros of a sum)** Find every number $x$ with $x^2 + 5 x+ 6 = 0$.
>
> > **TIP:**
> >
> > Read [Equation 2](#eq-expand-product) from right to left.

> **NOTE:**
>
> *Solution 3*.
>
> By [Equation 2](#eq-expand-product), the equation says that
>
> $$(x+ 3)(x+ 2) = 0.
> \tag{3}$$
>
> A product of two numbers is $0$ only when one of them is $0$. So $x+ 3 = 0$ or $x+ 2 = 0$, which gives $x= -3$ or $x= -2$.

> **NOTE:**
>
> **Definition 12 (Factoring a sum)**
>
> **Factoring a sum** is rewriting the [sum](algebra-sums.llms.md#def-summation) as a product [\[7\]](#ref-wikipedia_factorization), [\[8\]](#ref-wiktionary_factor).

> **NOTE:**
>
> **Example 9 (Factoring** $x^2 + 5 x+ 6$) [Equation 2](#eq-expand-product) [factors the sum](#def-factor-sum) $x^2 + 5 x+ 6$ into $(x+ 3)(x+ 2)$ when it is read from right to left. The factors show where the [sum](algebra-sums.llms.md#def-summation) is $0$, as in [Exercise 3](#exr-factor-sum), and [Figure 2](#fig-factor-sum) marks the two inputs. The [expanded product](#def-expand-product) shows the sum’s value at $x= 0$ instead, which is $6$.
>
> Show code
>
> ``` downlit
> x_values <- seq(-5.5, 0.5, length.out = 201)
> curve <- tibble::tibble(x = x_values, value = (x + 3) * (x + 2)) |>
>   labelled::set_variable_labels(x = "Input, x", value = "Value of the sum")
> marked_inputs <- tibble::tribble(
>   ~x, ~form,
>   -3, "Factored form",
>   -2, "Factored form",
>   0, "Expanded form"
> ) |>
>   dplyr::mutate(value = (x + 3) * (x + 2)) |>
>   labelled::set_variable_labels(form = "Shown by the")
>
> curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = value) +
>   ggplot2::geom_line() +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_point(
>     data = marked_inputs,
>     ggplot2::aes(colour = form, shape = form),
>     size = 3
>   ) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![A parabola that opens upward for x from -5.5 to 0.5. Two triangles mark where it crosses the horizontal axis, at x = -3 and x = -2. A circle marks its value 6 at x = 0.](algebra-polynomials_files/figure-html/fig-factor-sum-1.png)](algebra-polynomials_files/figure-html/fig-factor-sum-1.png "Figure 2: The curve of x² + 5x + 6, which is 0 at x = -3 and x = -2, where one of its factors is 0, and 6 at x = 0")
> >
> > Figure 2: The curve of x² + 5x + 6, which is 0 at x = -3 and x = -2, where one of its factors is 0, and 6 at x = 0

# 3 Quadratic equations

> **NOTE:**
>
> **Definition 13 (Completing the square)** **Completing the square** is rewriting a [quadratic polynomial](#def-quadratic-polynomial) in $x$ as a multiple of a [square](algebra-basics.llms.md#def-square) plus a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $k$, where the quantity squared is $x+ h$ for some number $h$ [\[9\]](#ref-wiktionary_completing_the_square), [\[10\]](#ref-wikipedia_completing_the_square):
>
> $${a_{2}} x^2 + {a_{1}} x+ {a_{0}} = {a_{2}} {\mathopen{}\left(x+ h\right)\mathclose{}}^{2} + k \tag{4}$$

> **NOTE:**
>
> **Exercise 4 (Completing the square in any quadratic polynomial)** Let ${a_{2}} \ne 0$, ${a_{1}}$, and ${a_{0}}$ be [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers).
>
> Write ${a_{2}} x^2 + {a_{1}} x+ {a_{0}}$ as a multiple of a [square](algebra-basics.llms.md#def-square) plus a number, by [completing the square](#def-completing-the-square).

> **NOTE:**
>
> *Solution 4*. By [Theorem 10 in Sums, Products and Quotients](algebra-sums.llms.md#thm-square-of-a-sum):
>
> $${\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> = x^2 + \frac{{a_{1}}}{{a_{2}}} x+ \frac{{a_{1}}^2}{4 {a_{2}}^2}
> \tag{5}$$
>
> Subtract the last [term](algebra-sums.llms.md#def-term) from both sides, and use the result in the second step:
>
> $$\begin{aligned}
> &{a_{2}} x^2 + {a_{1}} x+ {a_{0}}
> \\
> &= {a_{2}} \mathopen{}\left[x^2 + \frac{{a_{1}}}{{a_{2}}} x\right]\mathclose{} + {a_{0}}
> && \text{(factor out } {a_{2}} \text{)}
> \\
> &= {a_{2}} \mathopen{}\left[{\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2} - \frac{{a_{1}}^2}{4 {a_{2}}^2}\right]\mathclose{} + {a_{0}}
> && \text{(substitute)}
> \\
> &= {a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2} - \frac{{a_{1}}^2}{4 {a_{2}}} + {a_{0}}
> && \text{(multiply by } {a_{2}} \text{)}
> \\
> &= {a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2} - \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}}
> && \text{(combine the fractions)}
> \end{aligned}
> \tag{6}$$

> **NOTE:**
>
> **Theorem 1 (Every quadratic polynomial is a multiple of a square plus a number)** Every [quadratic polynomial](#def-quadratic-polynomial) is a multiple of a [square](algebra-basics.llms.md#def-square) plus a number: for a quadratic polynomial with [coefficients](#def-polynomial-coefficient) ${a_{2}} \ne 0$, ${a_{1}}$, and ${a_{0}}$, and every [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $x$,
>
> $${a_{2}} x^2 + {a_{1}} x+ {a_{0}}
> = {a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> - \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}}.
> \tag{7}$$

> **NOTE:**
>
> *Proof*. [Expand](#def-expand-product) the right side of [Equation 7](#eq-complete-square):
>
> $$\begin{aligned}
> &{a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> - \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}}
> \\
> &= {a_{2}} \mathopen{}\left[x^2 + \frac{{a_{1}}}{{a_{2}}} x+ \frac{{a_{1}}^2}{4 {a_{2}}^2}\right]\mathclose{}
> - \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}}
> && \text{(square of a sum)}
> \\
> &= {a_{2}} x^2 + {a_{1}} x+ \frac{{a_{1}}^2}{4 {a_{2}}}
> - \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}}
> && \text{(multiply by } {a_{2}} \text{)}
> \\
> &= {a_{2}} x^2 + {a_{1}} x+ \frac{4 {a_{2}} {a_{0}}}{4 {a_{2}}}
> && \text{(subtract the fractions)}
> \\
> &= {a_{2}} x^2 + {a_{1}} x+ {a_{0}}
> && \text{(cancel } 4 {a_{2}} \text{)}
> \end{aligned}
> \tag{8}$$
>
> The first step is [Theorem 10 in Sums, Products and Quotients](algebra-sums.llms.md#thm-square-of-a-sum).

> **NOTE:**
>
> **Example 10 (Finding the lowest point of a parabola)** Let ${g\mathopen{}\left(x\right)\mathclose{}} = 2 x^2 - 8 x+ 6$. [Complete the square](#def-completing-the-square), using [Theorem 1](#thm-complete-square):
>
> $$\begin{aligned}
> {g\mathopen{}\left(x\right)\mathclose{}}
> &= 2 {\mathopen{}\left(x+ \frac{-8}{2 \cdot 2}\right)\mathclose{}}^{2} - \frac{{\mathopen{}\left(-8\right)\mathclose{}}^{2} - 4 \cdot 2 \cdot 6}{4 \cdot 2}
> && \text{(substitute)}
> \\
> &= 2 {\mathopen{}\left(x+ \frac{-8}{4}\right)\mathclose{}}^{2} - \frac{64 - 48}{8}
> && \text{(multiply)}
> \\
> &= 2 {\mathopen{}\left(x- 2\right)\mathclose{}}^{2} - \frac{64 - 48}{8}
> && \text{(divide } -8 \text{ by } 4 \text{)}
> \\
> &= 2 {\mathopen{}\left(x- 2\right)\mathclose{}}^{2} - \frac{16}{8}
> && \text{(subtract)}
> \\
> &= 2 {\mathopen{}\left(x- 2\right)\mathclose{}}^{2} - 2
> && \text{(divide)}
> \end{aligned}
> \tag{9}$$
>
> The [square](algebra-basics.llms.md#def-square) ${\mathopen{}\left(x- 2\right)\mathclose{}}^{2}$ is never negative, it is multiplied by the positive number $2$, and it is $0$ only at $x= 2$. So the lowest [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) of the [parabola](#def-parabola) is $\mathopen{}\left(2, -2\right)\mathclose{}$, which [Figure 3](#fig-complete-square) marks.
>
> Show code
>
> ``` downlit
> x_values <- seq(0, 4, length.out = 201)
> parabola <- tibble::tibble(x = x_values, value = 2 * x^2 - 8 * x + 6) |>
>   labelled::set_variable_labels(
>     x = "Input, x",
>     value = "Value of the polynomial, g(x)"
>   )
> lowest_point <- tibble::tibble(x = 2, value = -2)
>
> parabola |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = value) +
>   ggplot2::geom_line() +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_point(data = lowest_point, colour = "firebrick", size = 3)
> ```
>
> > **NOTE:**
> >
> > [![A parabola that opens upward for x from 0 to 4. It falls from height 6 at x = 0, crosses the horizontal axis at x = 1, reaches a marked lowest point at (2, -2), crosses the axis again at x = 3, and rises back to height 6.](algebra-polynomials_files/figure-html/fig-complete-square-1.png)](algebra-polynomials_files/figure-html/fig-complete-square-1.png "Figure 3: The parabola of 2x² - 8x + 6 and its lowest point, which completing the square finds")
> >
> > Figure 3: The parabola of 2x² - 8x + 6 and its lowest point, which completing the square finds

> **NOTE:**
>
> **Definition 14 (Discriminant)** The **discriminant** of a [quadratic polynomial](#def-quadratic-polynomial) is the [square](algebra-basics.llms.md#def-square) of its middle [coefficient](#def-polynomial-coefficient) ${a_{1}}$ minus four times its [leading coefficient](#def-polynomial-leading-coefficient) ${a_{2}}$ times its last coefficient ${a_{0}}$ [\[11\]](#ref-wiktionary_discriminant), [\[12\]](#ref-wikipedia_discriminant).
>
> $$\text{discriminant} = {a_{1}}^2 - 4 {a_{2}} {a_{0}}
> \tag{10}$$

> **NOTE:**
>
> **Example 11 (Discriminants of three quadratic polynomials)** The three [quadratic polynomials](#def-quadratic-polynomial) in [Table 1](#tbl-discriminant) differ only in ${a_{0}}$, and their [discriminants](#def-discriminant) have different signs.
>
> > **NOTE:**
> >
> > | [Polynomial](#def-polynomial) | ${a_{1}}^2$ | $4 {a_{2}} {a_{0}}$ | Discriminant |
> > |:------------------------------|------------:|--------------------:|-------------:|
> > | $x^2 - 2 x- 3$                |         $4$ |               $-12$ |         $16$ |
> > | $x^2 - 2 x+ 1$                |         $4$ |                 $4$ |          $0$ |
> > | $x^2 - 2 x+ 2$                |         $4$ |                 $8$ |         $-4$ |
> >
> > Table 1: Discriminants of three quadratic polynomials that differ only in their [coefficient](#def-polynomial-coefficient)
>
> In [Figure 4](#fig-discriminant), the dot for a positive discriminant is to the right of $0$, the dot for a negative one is to the left, and the dot for the discriminant $0$ is on the line.
>
> Show code
>
> ``` downlit
> constants <- c(-3, 1, 2)
> discriminants <- tibble::tibble(constant = constants) |>
>   dplyr::mutate(
>     last_coefficient = factor(constant),
>     discriminant = (-2)^2 - 4 * 1 * constant
>   ) |>
>   labelled::set_variable_labels(
>     last_coefficient = "Last coefficient, c",
>     discriminant = "Discriminant"
>   )
>
> discriminants |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = discriminant, y = last_coefficient) +
>   ggplot2::geom_point(size = 3) +
>   ggplot2::geom_vline(xintercept = 0, colour = "grey60")
> ```
>
> > **NOTE:**
> >
> > [![A dot plot with one row for each polynomial and the discriminant on the horizontal axis. With last coefficient -3, the dot is at 16, right of a vertical line at 0. With last coefficient 1, it is on the line. With last coefficient 2, it is at -4, left of the line.](algebra-polynomials_files/figure-html/fig-discriminant-1.png)](algebra-polynomials_files/figure-html/fig-discriminant-1.png "Figure 4: Discriminants of three polynomials x² - 2x + c, with c equal to -3, 1, and 2: one positive, one zero, one negative")
> >
> > Figure 4: Discriminants of three polynomials x² - 2x + c, with c equal to -3, 1, and 2: one positive, one zero, one negative

> **NOTE:**
>
> **Definition 15 (Quadratic equation)** A **quadratic equation** is an equation in which a [quadratic polynomial](#def-quadratic-polynomial) equals $0$ [\[13\]](#ref-wikipedia_quadratic_equation), [\[14\]](#ref-wiktionary_quadratic_equation):
>
> $${a_{2}} x^2 + {a_{1}} x+ {a_{0}} = 0 \tag{11}$$

> **NOTE:**
>
> **Definition 16 (Solution of an equation)**
>
> A **solution** of an equation in one unknown number is a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) that makes the equation true when it takes the place of the unknown [\[15\]](#ref-wiktionary_solution), [\[16\]](#ref-wikipedia_equation_solving).

> **NOTE:**
>
> **Example 12 (A number that is a solution, and one that is not)** The number $5$ is a [solution of](#def-equation-solution) the [quadratic equation](#def-quadratic-equation) $x^2 - 6 x+ 5 = 0$, because the left side is $0$ when $x= 5$:
>
> $$\begin{aligned}
> 5^2 - 6 \cdot 5 + 5
> &= 25 - 30 + 5
> && \text{(multiply)}
> \\
> &= 0
> && \text{(add)}
> \end{aligned}
> \tag{12}$$
>
> The number $2$ is not a solution, because the left side is $2^2 - 6 \cdot 2 + 5 = -3$ when $x= 2$. In [Figure 5](#fig-equation-solution), the [solutions](#def-equation-solution) are the inputs where the curve meets the horizontal axis.
>
> Show code
>
> ``` downlit
> x_values <- seq(0, 6, length.out = 201)
> curve <- tibble::tibble(x = x_values, value = x^2 - 6 * x + 5) |>
>   labelled::set_variable_labels(
>     x = "Input, x",
>     value = "Value of the left side"
>   )
> marked_inputs <- tibble::tribble(
>   ~x, ~value, ~kind,
>   1,  0,      "Solution",
>   5,  0,      "Solution",
>   2,  -3,     "Not a solution"
> )
>
> kind_aes <- ggplot2::aes(colour = kind, shape = kind)
> curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = value) +
>   ggplot2::geom_line() +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_point(
>     data = marked_inputs,
>     mapping = kind_aes,
>     size = 3
>   ) +
>   ggplot2::labs(colour = NULL, shape = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![A parabola that opens upward for x from 0 to 6. Two triangles mark where it crosses the horizontal axis, at x = 1 and x = 5. A circle marks the curve at x = 2, where its height is -3.](algebra-polynomials_files/figure-html/fig-equation-solution-1.png)](algebra-polynomials_files/figure-html/fig-equation-solution-1.png "Figure 5: The curve of x² - 6x + 5, with the solutions 1 and 5 marked on the horizontal axis and the input 2 marked below it")
> >
> > Figure 5: The curve of x² - 6x + 5, with the solutions 1 and 5 marked on the horizontal axis and the input 2 marked below it

> **NOTE:**
>
> **Exercise 5 (Solving a quadratic equation)** Let ${a_{2}} \ne 0$, ${a_{1}}$, and ${a_{0}}$ be [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) for which the [discriminant](#def-discriminant) ${a_{1}}^2 - 4 {a_{2}} {a_{0}}$ is not negative.
>
> Find every [solution of](#def-equation-solution) the [quadratic equation](#def-quadratic-equation) ${a_{2}} x^2 + {a_{1}} x+ {a_{0}} = 0$.

> **NOTE:**
>
> *Solution 5*. Each line below holds for exactly the same numbers $x$ as the line before it:
>
> $$\begin{aligned}
> {a_{2}} x^2 + {a_{1}} x+ {a_{0}} &= 0
> \\
> {a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> - \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}} &= 0
> && \text{(complete the square)}
> \\
> {a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> &= \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}}
> && \text{(add the fraction)}
> \\
> {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> &= \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}^2}
> && \text{(divide by } {a_{2}} \text{)}
> \end{aligned}
> \tag{13}$$
>
> The second line is [Theorem 1](#thm-complete-square). The right side of the last line is not negative, so the numbers that have it as their [square](algebra-basics.llms.md#def-square) are its [square root](algebra-basics.llms.md#def-square-root) and the negative of that square root:
>
> $$\begin{aligned}
> x+ \frac{{a_{1}}}{2 {a_{2}}}
> &= \pm \frac{\sqrt{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}}{2 {a_{2}}}
> && \text{(take square roots)}
> \\
> x
> &= \frac{-{a_{1}} \pm \sqrt{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}}{2 {a_{2}}}
> && \text{(subtract } {a_{1}} / (2 {a_{2}}) \text{)}
> \end{aligned}
> \tag{14}$$
>
> The square root of $4 {a_{2}}^2$ is $2 \mathopen{}\left|{a_{2}}\right|\mathclose{}$, not $2 {a_{2}}$, but the sign $\pm$ gives the same two numbers either way.

> **NOTE:**
>
> **Theorem 2 (Quadratic formula: the sign of the discriminant decides how many real numbers solve a quadratic equation)** The sign of the [discriminant](#def-discriminant) decides how many [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) solve a [quadratic equation](#def-quadratic-equation). Let ${a_{2}} x^2 + {a_{1}} x+ {a_{0}}$ be a [quadratic polynomial](#def-quadratic-polynomial), and consider the equation ${a_{2}} x^2 + {a_{1}} x+ {a_{0}} = 0$ [\[17\]](#ref-wikipedia_quadratic_formula).
>
> - If the discriminant is positive, the equation has exactly two [solutions](#def-equation-solution):
>
>   $$x= \frac{-{a_{1}} \pm \sqrt{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}}{2 {a_{2}}}.
>   \tag{15}$$
>
> - If the discriminant is $0$, it has exactly one solution, $x= -{a_{1}} / (2 {a_{2}})$.
>
> - If the discriminant is negative, it has no solution.

> **NOTE:**
>
> *Proof*. By [Theorem 1](#thm-complete-square), a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $x$ solves the equation exactly when the first line of [Equation 16](#eq-quadratic-formula-proof) holds, and each later line holds for the same numbers $x$ as the line before it:
>
> $$\begin{aligned}
> {a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> - \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}} &= 0
> \\
> {a_{2}} {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> &= \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}}
> && \text{(add the fraction)}
> \\
> {\mathopen{}\left(x+ \frac{{a_{1}}}{2 {a_{2}}}\right)\mathclose{}}^{2}
> &= \frac{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}{4 {a_{2}}^2}
> && \text{(divide by } {a_{2}} \text{)}
> \end{aligned}
> \tag{16}$$
>
> The [denominator](algebra-sums.llms.md#def-denominator) $4 {a_{2}}^2$ is positive, so the right side has the sign of the [discriminant](#def-discriminant).
>
> - If the discriminant is positive, the last line holds for two numbers $x$:
>
>   $$\begin{aligned}
>   x+ \frac{{a_{1}}}{2 {a_{2}}}
>   &= \pm \frac{\sqrt{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}}{2 {a_{2}}}
>   && \text{(take square roots)}
>   \\
>   x
>   &= \frac{-{a_{1}} \pm \sqrt{{a_{1}}^2 - 4 {a_{2}} {a_{0}}}}{2 {a_{2}}}
>   && \text{(subtract } {a_{1}} / (2 {a_{2}}) \text{)}
>   \end{aligned}
>   \tag{17}$$
>
>   The sign $\pm$ covers both a positive and a negative ${a_{2}}$. The two [solutions](#def-equation-solution) differ, because the [square root](algebra-basics.llms.md#def-square-root) of a positive number is not $0$.
>
> - If the discriminant is $0$, the left side of the last line must be $0$, which happens only at $x= -{a_{1}} / (2 {a_{2}})$.
>
> - If the discriminant is negative, no real number solves the equation, because the [square](algebra-basics.llms.md#def-square) of a real number is never negative.

> **NOTE:**
>
> **Example 13 (Two solutions, one solution, and none)** The [quadratic formula](#thm-quadratic-formula) finds where each [polynomial](#def-polynomial) of [Example 11](#exm-discriminant) is $0$.
>
> - For $x^2 - 2 x- 3$, the [discriminant](#def-discriminant) is $16$, so there are two [solutions](#def-equation-solution):
>
>   $$\begin{aligned}
>   x
>   &= \frac{2 \pm \sqrt{16}}{2 \cdot 1}
>   && \text{(substitute into the quadratic formula)}
>   \\
>   &= \frac{2 \pm 4}{2}
>   && \text{(square root of } 16 \text{)}
>   \\
>   &= \frac{6}{2} \text{ or } \frac{-2}{2}
>   && \text{(add or subtract)}
>   \\
>   &= 3 \text{ or } -1.
>   && \text{(divide)}
>   \end{aligned}
>   \tag{18}$$
>
> - For $x^2 - 2 x+ 1$, the discriminant is $0$, so there is one solution, $x= 2 / 2 = 1$.
>
> - For $x^2 - 2 x+ 2$, the discriminant is $-4$, so no [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) is a solution.
>
> In [Figure 6](#fig-quadratic-formula), the solutions are the inputs where each [parabola](#def-parabola) meets the horizontal axis: the first crosses it twice, the second touches it once, and the third stays above it.
>
> Show code
>
> ``` downlit
> polynomials <- tibble::tribble(
>   ~discriminant, ~a0,
>   16,            -3,
>   0,             1,
>   -4,            2
> ) |>
>   dplyr::mutate(
>     panel = paste("Discriminant", discriminant),
>     panel = factor(panel, levels = panel)
>   )
> x_values <- seq(-2, 4, length.out = 301)
> three_parabolas <- tidyr::expand_grid(polynomials, x = x_values) |>
>   dplyr::mutate(value = x^2 - 2 * x + a0) |>
>   labelled::set_variable_labels(
>     x = "Input, x",
>     value = "Value of the polynomial"
>   )
> solution_inputs <- c(-1, 3, 1)
> solutions <- polynomials |>
>   dplyr::slice(1, 1, 2) |>
>   dplyr::mutate(x = solution_inputs, value = 0)
>
> three_parabolas |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = value) +
>   ggplot2::geom_line() +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_point(data = solutions, colour = "firebrick", size = 3) +
>   ggplot2::facet_wrap("panel")
> ```
>
> > **NOTE:**
> >
> > [![Three panels for x from -2 to 4, each with a parabola that opens upward and is lowest at x = 1. With discriminant 16, the parabola crosses the horizontal axis at two marked points, x = -1 and x = 3. With discriminant 0, it touches the axis at one marked point, x = 1. With discriminant -4, it stays above the axis, with its lowest point at height 1.](algebra-polynomials_files/figure-html/fig-quadratic-formula-1.png)](algebra-polynomials_files/figure-html/fig-quadratic-formula-1.png "Figure 6: Three parabolas whose discriminants are positive, zero, and negative, with the real solutions marked")
> >
> > Figure 6: Three parabolas whose discriminants are positive, zero, and negative, with the real solutions marked

> **NOTE:**
>
> **Example 14 (The speed at which cars needed 60 feet to stop)** The [`cars`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/cars.html) data in R give the speeds and stopping distances of 50 cars in the 1920s. R’s [`lm()`](https://rdrr.io/r/stats/lm.html) function fits a [quadratic polynomial](#def-quadratic-polynomial) to them. With rounded [coefficients](#def-polynomial-coefficient), the predicted stopping distance in feet at $x$ miles per hour is
>
> $$0.1 x^2 + 0.91 x+ 2.5.
> \tag{19}$$
>
> To find the speed at which this distance is $60$ feet, make the quadratic polynomial equal to $60$. Then subtract $60$ from both sides:
>
> $$0.1 x^2 + 0.91 x- 57.5 = 0.
> \tag{20}$$
>
> The [discriminant](#def-discriminant) is $0.91^2 - 4 \cdot 0.1 \cdot\mathopen{}\left(-57.5\right)\mathclose{} \approx 23.83$. It is positive, so the [quadratic formula](#thm-quadratic-formula) gives two [solutions](#def-equation-solution):
>
> $$\begin{aligned}
> x
> &\approx \frac{-0.91 \pm \sqrt{23.83}}{2 \cdot 0.1}
> && \text{(substitute)}
> \\
> &\approx 19.9 \text{ or } -29.0.
> && \text{(compute)}
> \end{aligned}
> \tag{21}$$
>
> A car’s speed is not negative, so the answer is about $19.9$ miles per hour. In [Figure 7](#fig-quadratic-formula-stopping), the [parabola](#def-parabola) meets the line at $60$ feet at both solutions, but the cars are only on the right side.
>
> The model never predicts a stopping distance of $0$ feet, because the quadratic polynomial in [Equation 19](#eq-stopping-distance) is never $0$. Its own discriminant is $0.91^2 - 4 \cdot 0.1 \cdot 2.5 \approx -0.17$, which is negative, so [Theorem 2](#thm-quadratic-formula) gives no solution.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > curve_speeds <- seq(-35, 27, by = 0.25)
> > curve_heights <- 0.1 * curve_speeds^2 + 0.91 * curve_speeds + 2.5
> > predicted <- tibble::tibble(
> >   speed = curve_speeds,
> >   dist = curve_heights
> > )
> > crossing_speeds <- c(19.9, -29)
> > crossing_names <- c("a speed", "not a speed")
> > crossings <- tibble::tibble(
> >   speed = crossing_speeds,
> >   dist = 60,
> >   answer = crossing_names
> > )
> > # a filled circle for the answer, a hollow one for the other solution
> > answer_shapes <- c(16, 1)
> > names(answer_shapes) <- crossing_names
> > solution_label <- "Solution"
> > speed_label <- "Speed (miles per hour)"
> > distance_label <- "Stopping distance (feet)"
> >
> > predicted |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = speed,
> >     y = dist
> >   ) +
> >   ggplot2::geom_point(
> >     data = datasets::cars,
> >     colour = "grey60"
> >   ) +
> >   ggplot2::geom_line(linewidth = 1) +
> >   ggplot2::geom_hline(
> >     yintercept = 60,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_point(
> >     data = crossings,
> >     mapping = ggplot2::aes(shape = answer),
> >     colour = "firebrick",
> >     size = 3
> >   ) +
> >   ggplot2::scale_shape_manual(
> >     name = solution_label,
> >     values = answer_shapes
> >   ) +
> >   ggplot2::xlab(speed_label) +
> >   ggplot2::ylab(distance_label) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > # the speeds and stopping distances in R's cars data
> > speed = [
> >     4, 4, 7, 7, 8, 9, 10, 10, 10, 11, 11, 12, 12, 12, 12, 13, 13,
> >     13, 13, 14, 14, 14, 14, 15, 15, 15, 16, 16, 17, 17, 17, 18, 18,
> >     18, 18, 19, 19, 19, 20, 20, 20, 20, 20, 22, 23, 24, 24, 24, 24, 25,
> > ]
> > distance = [
> >     2, 10, 4, 22, 16, 10, 18, 26, 34, 17, 28, 14, 20, 24, 28, 26, 34,
> >     34, 46, 26, 36, 60, 80, 20, 26, 54, 32, 40, 32, 40, 50, 42, 56,
> >     76, 84, 36, 46, 68, 32, 48, 52, 56, 64, 66, 54, 70, 92, 93, 120, 85,
> > ]
> > curve_speeds = [step / 4 for step in range(-140, 109)]
> > predicted = [0.1 * s**2 + 0.91 * s + 2.5 for s in curve_speeds]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.8), layout="constrained")
> > cars = ax.scatter(speed, distance, color="0.6")
> > curve = ax.plot(curve_speeds, predicted, color="black", linewidth=2)
> > level = ax.axhline(60, color="black", linestyle="dashed", linewidth=1)
> > answer = ax.scatter(
> >     [19.9], [60],
> >     color="firebrick", zorder=3, label="a speed",
> > )
> > other = ax.scatter(
> >     [-29], [60],
> >     facecolors="none", edgecolors="firebrick", zorder=3,
> >     label="not a speed",
> > )
> > ax.set_xlabel("Speed (miles per hour)")
> > ax.set_ylabel("Stopping distance (feet)")
> > legend = fig.legend(
> >     title="Solution", loc="outside lower center", ncol=2
> > )
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![A parabola of the predicted stopping distance against the speed, from -35 to 27 miles per hour. It meets a dashed horizontal line at 60 feet twice, at a hollow point near -29 and at a filled red point near 19.9. The 50 cars are gray points around the right side of the parabola, from 4 to 25 miles per hour.](algebra-polynomials_files/figure-html/quadratic-formula-stopping-r-1.png)](algebra-polynomials_files/figure-html/quadratic-formula-stopping-r-1.png "Figure 7: The predicted stopping distance (curve), the 50 cars (gray), and the two solutions of Equation 20 (red).")
> >
> > ## Python
> >
> > [![A parabola of the predicted stopping distance against the speed, from -35 to 27 miles per hour. It meets a dashed horizontal line at 60 feet twice, at a hollow point near -29 and at a filled red point near 19.9. The 50 cars are gray points around the right side of the parabola, from 4 to 25 miles per hour.](algebra-polynomials_files/figure-html/quadratic-formula-stopping-python-1.png)](algebra-polynomials_files/figure-html/quadratic-formula-stopping-python-1.png "Figure 7: The predicted stopping distance (curve), the 50 cars (gray), and the two solutions of Equation 20 (red).")
> >
> > Figure 7: The predicted stopping distance (curve), the 50 cars (gray), and the two [solutions](#def-equation-solution) of [Equation 20](#eq-stopping-distance-60) (red).

# 4 Even and odd functions

> **NOTE:**
>
> **Definition 17 (Even function)** Let $D \subseteq \mathbb{R}$ be a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) that contains $-x$ whenever it contains $x$. An **[even function](https://en.wiktionary.org/wiki/even_function)** [\[18\]](#ref-wikipedia_even_odd_functions) is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : D \to \mathbb{R}$ that satisfies
>
> $$f(-x) = f(x)
> \tag{22}$$
>
> for every $x \in D$.

> **NOTE:**
>
> **Example 15 (The square function is even)** Let $f(x) = x^2$ for every $x \in \mathbb{R}$. For every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$,
>
> $$\begin{aligned}
> f(-x) &= (-x)^2 \\
> &= x^2 \\
> &= f(x),
> \end{aligned}
> \tag{23}$$
>
> so $f$ is an [even function](#def-even-function). [Figure 8](#fig-even-function-square) shows the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$, a [parabola](#def-parabola). Each [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, f(x))$ on the graph has a partner $(-x, f(x))$ at the same height, so reflecting the graph across the vertical axis leaves it unchanged.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_values <- seq(-2, 2, length.out = 401)
> > square_values <- x_values^2
> > curve <- tibble::tibble(x = x_values, y = square_values)
> > mirror_points <- tibble::tribble(
> >   ~x, ~y,
> >   -1.5, 2.25,
> >   1.5, 2.25
> > )
> >
> > curve |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x, y = y) +
> >   ggplot2::geom_vline(xintercept = 0, linetype = "dotted") +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_line(data = mirror_points, linetype = "dashed") +
> >   ggplot2::geom_point(data = mirror_points, size = 2.5)
> > ```
> >
> > [![The parabola y equals x squared for x from -2 to 2. Two filled dots mark the points (-1.5, 2.25) and (1.5, 2.25), joined by a dashed horizontal segment that the vertical axis cuts in half. A dotted vertical line marks the vertical axis, the mirror line of the graph.](algebra-polynomials_files/figure-html/even-function-square-plot-1.png)](algebra-polynomials_files/figure-html/even-function-square-plot-1.png "Figure 8: The graph of the even function f(x) = x^2. The points at x = -1.5 and x = 1.5 have the same height, 2.25, so the vertical axis (dotted) is a mirror line of the graph.")
> >
> > Figure 8: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [even function](#def-even-function) $f(x) = x^2$. The [points](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) at $x = -1.5$ and $x = 1.5$ have the same height, $2.25$, so the vertical axis (dotted) is a mirror line of the graph.

> **NOTE:**
>
> **Definition 18 (Odd function)** Let $D \subseteq \mathbb{R}$ be a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) that contains $-x$ whenever it contains $x$. An **[odd function](https://en.wiktionary.org/wiki/odd_function)** [\[18\]](#ref-wikipedia_even_odd_functions) is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : D \to \mathbb{R}$ that satisfies
>
> $$f(-x) = -f(x)
> \tag{24}$$
>
> for every $x \in D$.

> **NOTE:**
>
> **Example 16 (The cube function is odd)** Let $f(x) = x^3$ for every $x \in \mathbb{R}$. For every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$,
>
> $$\begin{aligned}
> f(-x) &= (-x)^3 \\
> &= -x^3 \\
> &= -f(x),
> \end{aligned}
> \tag{25}$$
>
> so $f$ is an [odd function](#def-odd-function). [Figure 9](#fig-odd-function-cube) shows the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$. Each [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, f(x))$ on the graph has a partner $(-x, -f(x))$, on the other side of the origin and at the same distance from it, so rotating the graph half a turn about the origin leaves it unchanged.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_values <- seq(-1.5, 1.5, length.out = 401)
> > cube_values <- x_values^3
> > curve <- tibble::tibble(x = x_values, y = cube_values)
> > partner_points <- tibble::tribble(
> >   ~x, ~y,
> >   -1.2, -1.728,
> >   1.2, 1.728
> > )
> > origin <- tibble::tibble(x = 0, y = 0)
> >
> > curve |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x, y = y) +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_line(data = partner_points, linetype = "dashed") +
> >   ggplot2::geom_point(data = partner_points, size = 2.5) +
> >   ggplot2::geom_point(data = origin, size = 2.5, shape = 1)
> > ```
> >
> > [![The curve y equals x cubed for x from -1.5 to 1.5. Two filled dots mark the points (-1.2, -1.728) and (1.2, 1.728), joined by a dashed segment whose midpoint is the origin. An open dot marks the origin.](algebra-polynomials_files/figure-html/odd-function-cube-plot-1.png)](algebra-polynomials_files/figure-html/odd-function-cube-plot-1.png "Figure 9: The graph of the odd function f(x) = x^3. The points at x = -1.2 and x = 1.2 have opposite heights, -1.728 and 1.728, and the dashed segment between them passes through the origin (open dot) at its midpoint.")
> >
> > Figure 9: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [odd function](#def-odd-function) $f(x) = x^3$. The [points](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) at $x = -1.2$ and $x = 1.2$ have opposite heights, $-1.728$ and $1.728$, and the dashed segment between them passes through the origin (open dot) at its midpoint.

> **NOTE:**
>
> **Example 17 (A function that is neither even nor odd)** Let $f(x) = x^2 + x$ for every $x \in \mathbb{R}$. At $x = 1$,
>
> $$\begin{aligned}
> f(-1) &= (-1)^2 + (-1) \\
> &= 0,
> \end{aligned}
> \tag{26}$$
>
> while $f(1) = 2$ and $-f(1) = -2$. So $f(-1)$ equals neither $f(1)$ nor $-f(1)$, and $f$ is neither an [even function](#def-even-function) nor an [odd function](#def-odd-function). One value of $x$ where the condition fails is enough, because each definition asks for its equation at every $x$ in the [domain](https://morrison-lab.github.io/mcs/functions.html#def-domain).

# 5 Affine and linear functions of one variable

> **NOTE:**
>
> **Definition 19 (Affine function of one variable)** A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f: \mathbb{R}\to \mathbb{R}$ is **affine** [\[19\]](#ref-wikipedia_affine_transformation) if there are numbers $m$ and $b$ such that
>
> $$f(x) = m x + b \quad \text{for all } x \in \mathbb{R}$$

> **NOTE:**
>
> **Definition 20 (Slope)** In the formula $f(x) = m x + b$ for an affine function $f$ ([Definition 19](#def-affine-function)), $m$ is called the **slope** of $f$ [\[20\]](#ref-wikipedia_slope).

> **NOTE:**
>
> **Definition 21 (Intercept, y-intercept)** The **intercept** (or **y-intercept**) of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f$ whose [domain](https://morrison-lab.github.io/mcs/functions.html#def-domain) contains $0$ is $f(0)$, the height at which the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ crosses the vertical axis.

> **NOTE:**
>
> **Definition 22 (Intercept term)** When a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) is written as [terms](algebra-sums.llms.md#def-term) added together, its **intercept term** is the [term](algebra-sums.llms.md#def-term) with no factor of the [input](https://morrison-lab.github.io/mcs/functions.html#def-argument). When every other term has a factor of the input, the intercept ([Definition 21](#def-intercept)) of the function is this term.

> **NOTE:**
>
> **Definition 23 (x-intercept)** An **x-intercept** of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f$ is an [input](https://morrison-lab.github.io/mcs/functions.html#def-argument) $x$ with $f(x) = 0$, a point where the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ crosses the horizontal axis. A function can have no x-intercept, one, or many.

> **NOTE:**
>
> *Remark 2* (Intercepts of an affine function). For an affine function $f(x) = m x + b$ ([Definition 19](#def-affine-function)):
>
> - the [intercept term](#def-intercept-term) is $b$,
> - the [intercept](#def-intercept) is $f(0) = b$,
> - if $m \ne 0$, the only [x-intercept](#def-x-intercept) is $-b / m$.

> **NOTE:**
>
> **Definition 24 (Linear function of one variable)** A function $f: \mathbb{R}\to \mathbb{R}$ is **linear** [\[21\]](#ref-wikipedia_linear_function) if it is affine ([Definition 19](#def-affine-function)) with intercept $0$; that is, if there is a number $m$ such that
>
> $$f(x) = m x \quad \text{for all } x \in \mathbb{R}$$

> **NOTE:**
>
> **Exercise 6 (When does a line pass through the origin?)** An [affine function](#def-affine-function) $f(x) = m x + b$ is fixed by its two numbers $m$ and $b$, such as $3 - x$ or $-x$.
>
> > **TIP:**
> >
> > The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of a function contains the [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, y)$ exactly when $y$ is the function’s output at $x$.
>
> For which values of $m$ and $b$ does the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f(x) = m x + b$ pass through the origin $(0, 0)$?

> **NOTE:**
>
> *Solution 6*. The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f(x) = m x + b$ passes through the origin exactly when $b = 0$, whatever $m$ is. The graph holds the origin when the output at $x = 0$ is $0$, and the output at $x = 0$ is $f(0) = m \cdot 0 + b = b$. So $-x$ passes through the origin, and $3 - x$ does not. The [intercept term](#def-intercept-term) $b$ moves the graph up or down, and the [slope](#def-slope) $m$ tilts it.

> **NOTE:**
>
> **Theorem 3 (Intercept and slope of an affine function)** Let $f(x) = m x + b$ be an affine function ([Definition 19](#def-affine-function)).
>
> 1.  The intercept is the value at zero: $f(0) = b$.
> 2.  The slope is the change in $f$ per unit change in $x$: for any $x_1 \neq x_2$, $$\frac{f(x_2) - f(x_1)}{x_2 - x_1} = m$$
> 3.  So $f$ determines its slope and intercept: if also $f(x) = m' x + b'$ for all $x$, then $m' = m$ and $b' = b$.

> **NOTE:**
>
> *Proof*. **Part 1.**
>
> $$\begin{aligned}
> f(0)
> &= m \cdot 0 + b
> && \text{(}\href{#def-affine-function}{\text{Definition~19}}\text{)}
> \\&= 0 + b
> && \text{(any number times } 0 \text{ is } 0 \text{)}
> \\&= b + 0
> && \text{(}\href{algebra-sums.html#thm-sum-symmetric}{\text{Theorem~2 in Sums, Products and Quotients}}\text{)}
> \\&= b
> && \text{(}\href{algebra-sums.html#thm-add-ident}{\text{Theorem~1 in Sums, Products and Quotients}}\text{)}
> \end{aligned}$$
>
> **Part 2.** First the numerator:
>
> $$\begin{aligned}
> f(x_2) - f(x_1)
> &= (m x_2 + b) - (m x_1 + b)
> && \text{(}\href{#def-affine-function}{\text{Definition~19}}\text{)}
> \\&= m x_2 + b - m x_1 - b
> && \text{(subtracting a sum subtracts each term)}
> \\&= m x_2 - m x_1 + b - b
> && \text{(}\href{algebra-sums.html#thm-sum-symmetric}{\text{Theorem~2 in Sums, Products and Quotients}}\text{, swapping } b \text{ and } {-m x_1} \text{)}
> \\&= (m x_2 - m x_1) + (b - b)
> && \text{(}\href{algebra-sums.html#thm-sum-assoc}{\text{Theorem~3 in Sums, Products and Quotients}}\text{)}
> \\&= (m x_2 - m x_1) + 0
> && (b - b = 0)
> \\&= m x_2 - m x_1
> && \text{(}\href{algebra-sums.html#thm-add-ident}{\text{Theorem~1 in Sums, Products and Quotients}}\text{)}
> \\&= m x_2 + m (-x_1)
> && (-(m x_1) = m (-x_1) \text{, by }\href{algebra-basics.html#thm-negative-one}{\text{Theorem~8 in Equalities, Inequalities and Minimizers}}\text{ and }\href{algebra-sums.html#thm-prod-assoc}{\text{Theorem~6 in Sums, Products and Quotients}}\text{)}
> \\&= m (x_2 + (-x_1))
> && \text{(}\href{algebra-sums.html#thm-mult-distr}{\text{Theorem~8 in Sums, Products and Quotients}}\text{, read right to left)}
> \\&= m (x_2 - x_1)
> && \text{(adding a negative is subtracting)}
> \end{aligned}$$
>
> Then, writing $d = x_2 - x_1$, which is not $0$ because $x_1 \neq x_2$,
>
> $$\begin{aligned}
> \frac{f(x_2) - f(x_1)}{x_2 - x_1}
> &= \frac{m d}{d}
> && \text{(the numerator above)}
> \\&= (m d) \cdot\frac{1}{d}
> && \text{(}\href{algebra-sums.html#thm-prod-div}{\text{Theorem~7 in Sums, Products and Quotients}}\text{)}
> \\&= m \cdot\mathopen{}\left(d \cdot\frac{1}{d}\right)\mathclose{}
> && \text{(}\href{algebra-sums.html#thm-prod-assoc}{\text{Theorem~6 in Sums, Products and Quotients}}\text{)}
> \\&= m \cdot\frac{d}{d}
> && \text{(}\href{algebra-sums.html#thm-prod-div}{\text{Theorem~7 in Sums, Products and Quotients}}\text{)}
> \\&= m \cdot 1
> && \text{(a nonzero number divided by itself is } 1 \text{)}
> \\&= m
> && \text{(}\href{algebra-sums.html#thm-mult-one}{\text{Theorem~4 in Sums, Products and Quotients}}\text{)}
> \end{aligned}$$
>
> **Part 3.** Part 1, applied to each formula, gives
>
> $$\begin{aligned}
> b &= f(0) \\
> &= b'.
> \end{aligned}$$
>
> Part 2 with $x_1 = 0$ and $x_2 = 1$, applied to each formula, gives
>
> $$\begin{aligned}
> m &= f(1) - f(0) \\
> &= m'.
> \end{aligned}$$

> **NOTE:**
>
> **Example 18 (An affine function, and a linear one)** $f(x) = 2x + 3$ is affine with slope $2$ and intercept $3$. By [Theorem 3](#thm-affine-function-props), $f(0) = 3$, and each unit step in $x$ raises $f$ by $2$: for example, $f(1) = 5$ and $f(2) = 7$. Its intercept is not $0$, so it is not linear.
>
> $g(x) = -\tfrac{1}{2} x$ is affine with intercept $0$, so it is linear: $g(0) = 0$, and each unit step in $x$ lowers $g$ by $\tfrac{1}{2}$.

> **NOTE:**
>
> *Remark 3* (Elementary algebra calls $m x + b$ “linear”). Elementary algebra usually calls $f(x) = m x + b$ a *linear function*, because its graph is a straight line. This site calls that an affine function and keeps “linear” for the case $b = 0$, because that is the sense used in linear algebra, where a [linear map](https://morrison-lab.github.io/lads/linear-algebra-linear-maps.html#def-linear-map) must send $0$ to $0$ ([theorem](https://morrison-lab.github.io/lads/linear-algebra-linear-maps.html#thm-linear-map-zero)).

> **NOTE:**
>
> **Theorem 4 (The graph of an affine function passes through the origin exactly when its intercept term is zero)** Let $f(x) = m x + b$ be an [affine function](#def-affine-function). The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ contains the origin $(0, 0)$ [if and only if](https://morrison-lab.github.io/mcs/proof-writing.html#def-iff) its [intercept term](#def-intercept-term) $b$ is $0$:
>
> $$(0, 0) \in \text{graph of } f
> \iff b = 0
> \tag{27}$$

> **NOTE:**
>
> *Proof*. The first step uses the [definition of graph](https://morrison-lab.github.io/mcs/functions.html#def-graph):
>
> $$\begin{aligned}
> (0, 0) \in \text{graph of } f
> &\iff f(0) = 0
> && \text{(definition of graph)}
> \\&\iff b = 0
> && \text{(}\href{#thm-affine-function-props}{\text{Theorem~3}}\text{, part 1: } f(0) = b \text{)}
> \end{aligned}
> \tag{28}$$

> **NOTE:**
>
> **Example 19 (Which of two lines passes through the origin)**
>
> The [affine function](#def-affine-function) $f(x) = -x$ has [intercept term](#def-intercept-term) $0$, so by [Theorem 4](#thm-affine-origin) its [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) passes through the origin: $f(0) = 0$. The affine function $g(x) = 3 - x$ has intercept term $3$, so its graph misses the origin: $g(0) = 3$.

> **NOTE:**
>
> **Theorem 5 (Changing the intercept term adds a constant to every output)** Let $f(x) = m x + b$ and $g(x) = m x + (b + \delta)$ be [affine functions](#def-affine-function) with the same [slope](#def-slope) $m$, whose [intercept terms](#def-intercept-term) differ by $\delta$. Then $g$ adds the constant $\delta$ to every output of $f$, that is, for every $x \in \mathbb{R}$,
>
> $$g(x) = f(x) + \delta
> \tag{29}$$

> **NOTE:**
>
> *Proof*. For any $x \in \mathbb{R}$,
>
> $$\begin{aligned}
> g(x)
> &= m x + (b + \delta)
> && \text{(definition of } g \text{)}
> \\&= (m x + b) + \delta
> && \text{(}\href{algebra-sums.html#thm-sum-assoc}{\text{Theorem~3 in Sums, Products and Quotients}}\text{)}
> \\&= f(x) + \delta
> && \text{(definition of } f \text{)}
> \end{aligned}
> \tag{30}$$

> **NOTE:**
>
> **Example 20 (A linear and an affine function with the same slope)** Take the [slope](#def-slope) $m = 2$ and compare the [linear function](#def-linear-function) $f(x) = 2x$, which has [intercept term](#def-intercept-term) $0$, with the [affine function](#def-affine-function) $g(x) = 2x + 1$, which has intercept term $1$. [Figure 10](#fig-affine-linear-same-slope) plots both. The chunk computes the two [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) on a grid of inputs, so the plot and the numbers quoted below come from the same arrays.
>
> Show code
>
> ``` python
> import numpy as np
> import matplotlib.pyplot as plt
>
> # One slope, two intercept terms: the only difference between the two functions.
> slope = 2.0
> intercept_lin, intercept_aff = 0.0, 1.0
>
> # Evaluate both on one grid of inputs; the plot and the text read these arrays.
> x_grid = np.linspace(-2, 2, 101)
> f_lin = slope * x_grid + intercept_lin
> g_aff = slope * x_grid + intercept_aff
>
> fig, ax = plt.subplots(figsize=(4.5, 3.5), layout="constrained")
> ax.plot(x_grid, f_lin, label="linear: $f(x) = 2x$");
> ax.plot(x_grid, g_aff, label="affine: $g(x) = 2x + 1$");
> # Mark the output at x = 0, which is the intercept term by definition.
> ax.plot([0], [intercept_aff], "o", color="C1");
> ax.axhline(0, color="gray", linewidth=0.5);
> ax.axvline(0, color="gray", linewidth=0.5);
> ax.set_xlabel("Input, $x$");
> ax.set_ylabel("Output");
> fig.legend(loc="outside lower center", ncol=2);
> plt.show()
> ```
>
> > **NOTE:**
> >
> > [![A plot of two parallel straight lines with slope 2. The lower line passes through the origin. The upper line is shifted up by one unit and crosses the vertical axis at 1, marked with a dot.](algebra-polynomials_files/figure-html/fig-affine-linear-same-slope-1.png)](algebra-polynomials_files/figure-html/fig-affine-linear-same-slope-1.png "Figure 10: A linear function (intercept term 0) and an affine function (intercept term 1) with the same slope 2. The affine line is the linear one shifted up by its intercept term, so it crosses the vertical axis at 1.")
> >
> > Figure 10: A linear function (intercept term 0) and an affine function (intercept term 1) with the same slope 2. The affine line is the linear one shifted up by its intercept term, so it crosses the vertical axis at 1.
>
> The [affine](#def-affine-function) line is the linear line moved up by the intercept term. Doubling the input shows the other difference. The next chunk doubles $x = 1$ and compares the output at the doubled input with twice the original output.
>
> Show code
>
> ``` python
> # Compare the output at 2x with twice the output at x, at x = 1, for each function.
> # A linear function scales exactly; an affine one does not,
> # because doubling the input doubles the slope term but leaves the intercept term alone.
> x0 = 1.0
> gap = {}
> for name, intercept in [("linear", intercept_lin), ("affine", intercept_aff)]:
>     out_of_double = slope * (2 * x0) + intercept
>     double_of_out = 2 * (slope * x0 + intercept)
>     gap[name] = double_of_out - out_of_double
>     print(f"{name}: output at 2x = {out_of_double}, twice the output at x = {double_of_out}")
> #> linear: output at 2x = 4.0, twice the output at x = 4.0
> #> affine: output at 2x = 5.0, twice the output at x = 6.0
> ```
>
> For the linear function $f$ the two numbers agree. For the affine function $g$ they differ by 1, which is its intercept term.

> **NOTE:**
>
> *Remark 4* (Changing the intercept term moves the graph up or down). By [Theorem 5](#thm-affine-intercept-shift), each [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, f(x))$ of the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ has the point $(x, f(x) + \delta)$ of the graph of $g$ in the same column, the vertical line through $x$:
>
> - **Above:** $\delta > 0$ puts that point directly above $(x, f(x))$.
> - **Below:** $\delta < 0$ puts that point directly below $(x, f(x))$.
>
> The graph of $g$ is therefore the graph of $f$ moved up or down by $\mathopen{}\left|\delta\right|\mathclose{}$, and both graphs keep the [slope](#def-slope) $m$.

# 6 Limits of sequences

> **NOTE:**
>
> **Definition 25 (Limit of a sequence)** A [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $L$ is the **limit** of a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $(a_n)$ of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) [\[22\]](#ref-wikipedia_limit_of_a_sequence), written $\lim_{n \to \infty} a_n = L$ or $a_n \to L$, if for every $\varepsilon> 0$ there is a natural number $N$ such that
>
> $$\mathopen{}\left|a_n - L\right|\mathclose{} < \varepsilon\quad \text{for every } n \ge N.$$

> **NOTE:**
>
> **Example 21 (The limit of a sequence)** $a_n = \frac{1}{n}$ has limit $0$. Given $\varepsilon> 0$, take $N$ to be any natural number larger than $\frac{1}{\varepsilon}$. For every $n \ge N$, $\mathopen{}\left|\frac{1}{n} - 0\right|\mathclose{} = \frac{1}{n} \le \frac{1}{N} < \varepsilon$. For example, with $\varepsilon= 0.01$, take $N = 101$: every $n \ge 101$ has $\frac{1}{n} \le \frac{1}{101} < 0.01$.

> **NOTE:**
>
> **Definition 26 (Convergent sequence (converges))** A sequence $(a_n)$ of real numbers **converges** to a real number $L$ if $L$ is its limit ([Definition 25](#def-sequence-limit)). A sequence that converges to some real number is **convergent**.

> **NOTE:**
>
> **Example 22 (A convergent sequence)** $a_n = \frac{1}{n}$ converges to $0$, because $0$ is its limit ([Example 21](#exm-sequence-limit)), so $a_n = \frac{1}{n}$ is convergent.

> **NOTE:**
>
> **Definition 27 (Divergent sequence (diverges))** A sequence that does not converge ([Definition 26](#def-convergent-sequence)) to any real number **diverges**, and a sequence that diverges is **divergent**.

> **NOTE:**
>
> **Example 23 (A divergent sequence)** $c_n = n$ diverges. For any real number $L$ and $\varepsilon= 1$, every $n > L + 1$ has $\mathopen{}\left|n - L\right|\mathclose{} > 1$, so no $N$ works. For example, with $L = 5$, every $n \ge 7$ has $\mathopen{}\left|n - 5\right|\mathclose{} \ge 2$. It diverges to $\infty$: for every real number $M$, every $n \ge N$ has $c_n = n > M$ when $N$ is a natural number larger than $M$.

> **NOTE:**
>
> **Definition 28 (Divergence of a sequence to infinity)** A [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $(a_n)$ of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) **diverges to** $\infty$, written $\lim_{n \to \infty} a_n = \infty$, if for every real number $M$ there is a natural number $N$ such that $a_n > M$ for every $n \ge N$.

# 7 Series

> **NOTE:**
>
> **Definition 29 (Non-decreasing sequence)** A [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $a_1, a_2, \ldots$ of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) or of [extended non-negative reals](https://morrison-lab.github.io/mcs/sets.html#def-extended-nonneg-reals) is **non-decreasing** if each term is at least as large as the one before it:
>
> $$a_n \le a_{n+1} \quad \text{for every } n \in \mathbb{N}$$

> **NOTE:**
>
> **Example 24 (Non-decreasing and not)**
>
> - $1, 2, 2, 3, 3, 3, \ldots$ is non-decreasing: a term may equal the one before it.
>
> - $1, 2, \infty, \infty, \ldots$ is non-decreasing, because $\infty$ is greater than every real number.
>
> - $1, \frac{1}{2}, \frac{1}{3}, \ldots$ is not non-decreasing, because
>
>   $$\begin{aligned}
>   a_2 &= \frac{1}{2} \\
>   &< 1 \\
>   &= a_1.
>   \end{aligned}$$

> **NOTE:**
>
> **Definition 30**
>
> #### Partial sum
>
> Let $a_1, a_2, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) or of [extended non-negative reals](https://morrison-lab.github.io/mcs/sets.html#def-extended-nonneg-reals). For each $n \in \mathbb{N}$, its $n$th **partial sum** [\[23\]](#ref-wikipedia_series_mathematics) is the [sum](algebra-sums.llms.md#def-summation) of its first $n$ terms:
>
> $$s_n \stackrel{\text{def}}{=}\sum_{i=1}^na_i = a_1 + \cdots + a_n$$

> **NOTE:**
>
> **Example 25 (Partial sums of halves)** For $a_i = 1/2^i$, the sequence $\frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \ldots$, the first three partial sums are $s_1 = \frac{1}{2}$,
>
> $$\begin{aligned}
> s_2 &= \frac{1}{2} + \frac{1}{4} \\
> &= \frac{3}{4},
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> s_3 &= \frac{3}{4} + \frac{1}{8} \\
> &= \frac{7}{8}.
> \end{aligned}$$
>
> In general, $s_n = 1 - 1/2^n$.

> **NOTE:**
>
> **Definition 31 (Infinite sum, series)** Let $a_1, a_2, \ldots$ be a sequence in $[0, \infty]$, with partial sums $s_n$ ([Definition 30](#def-partial-sum)). The **infinite sum** (also called a **series**) [\[23\]](#ref-wikipedia_series_mathematics) $\sum_{i=1}^{\infty} a_i$ is the limit of the partial sums:
>
> $$\sum_{i=1}^{\infty} a_i \stackrel{\text{def}}{=}\lim_{n \to \infty} s_n$$
>
> Here the limit is a real number when the partial sums are real numbers that [converge](algebra-polynomials.llms.md#def-convergent-sequence) to it, and it is $\infty$ when the partial sums [diverge to](algebra-polynomials.llms.md#def-diverges-to-infinity) $\infty$ or some partial sum is $\infty$. Sums with other index ranges, such as $\sum_{k=0}^{\infty} a_k$, are defined the same way.

> **NOTE:**
>
> **Example 26 (A finite and an infinite sum)**
>
> - For $a_i = 1/2^i$, the partial sums $s_n = 1 - 1/2^n$ ([Example 25](#exm-partial-sum)) converge to $1$, because $1/2^n \to 0$. So $\sum_{i=1}^{\infty} 1/2^i = 1$.
> - For $a_i = 1$, the partial sums are $s_n = n$, which diverge to $\infty$. So $\sum_{i=1}^{\infty} 1 = \infty$.

> **NOTE:**
>
> **Lemma 1 (Sums of non-negative terms)** Let $a_1, a_2, \ldots$ be values in $[0, \infty]$, with partial sums $s_n$ ([Definition 30](#def-partial-sum)), where $x + \infty = \infty$ for every $x$ in $[0, \infty]$. Then the partial sums are [non-decreasing](#def-non-decreasing), $s_1 \le s_2 \le \cdots$, so their [limit](algebra-polynomials.llms.md#def-sequence-limit), the infinite sum $\sum_{i=1}^{\infty} a_i$ ([Definition 31](#def-infinite-sum)), always exists, and it is either a finite number or $\infty$.

> **NOTE:**
>
> *Proof*. For each $n$:
>
> $$\begin{aligned}
> s_{n+1}
> &= s_n + a_{n+1}
> && \text{(definition of } s_{n+1} \text{)} \\
> &\ge s_n
> && \text{(} a_{n+1} \ge 0 \text{)}
> \end{aligned}$$
>
> If some partial sum $s_N$ is $\infty$, then $s_n = \infty$ for every $n \ge N$, so the limit is $\infty$. Otherwise, the [partial sums](#def-partial-sum) form a [non-decreasing sequence](#def-non-decreasing) of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). If that [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) is [bounded above](algebra-convexity.llms.md#def-bounded-above), it [converges](algebra-polynomials.llms.md#def-convergent-sequence) to a finite number [\[24\]](#ref-wikipedia_monotone_convergence_theorem). If it is not bounded above, then for every number $M$ some $s_N$ exceeds $M$, and so does every later $s_n \ge s_N$; the limit is $\infty$.

# Definitions on this page

- [Definition 1 (Constant function)](#def-constant-function)
- [Definition 2 (Polynomial)](#def-polynomial)
- [Definition 3 (Coefficients of a polynomial)](#def-polynomial-coefficient)
- [Definition 4 (Degree of a polynomial)](#def-polynomial-degree)
- [Definition 5 (Leading coefficient)](#def-polynomial-leading-coefficient)
- [Definition 6 (Quadratic polynomial)](#def-quadratic-polynomial)
- [Definition 7 (Cubic polynomial)](#def-cubic-polynomial)
- [Definition 8 (Parabola)](#def-parabola)
- [Definition 9 (Monomial (power product))](#def-monomial)
- [Definition 10 (Degree of a monomial)](#def-monomial-degree)
- [Definition 11 (Expanding a product)](#def-expand-product)
- [Definition 12 (Factoring a sum)](#def-factor-sum)
- [Definition 13 (Completing the square)](#def-completing-the-square)
- [Definition 14 (Discriminant)](#def-discriminant)
- [Definition 15 (Quadratic equation)](#def-quadratic-equation)
- [Definition 16 (Solution of an equation)](#def-equation-solution)
- [Definition 17 (Even function)](#def-even-function)
- [Definition 18 (Odd function)](#def-odd-function)
- [Definition 19 (Affine function of one variable)](#def-affine-function)
- [Definition 20 (Slope)](#def-slope)
- [Definition 21 (Intercept, y-intercept)](#def-intercept)
- [Definition 22 (Intercept term)](#def-intercept-term)
- [Definition 23 (x-intercept)](#def-x-intercept)
- [Definition 24 (Linear function of one variable)](#def-linear-function)
- [Definition 25 (Limit of a sequence)](#def-sequence-limit)
- [Definition 26 (Convergent sequence (converges))](#def-convergent-sequence)
- [Definition 27 (Divergent sequence (diverges))](#def-divergent-sequence)
- [Definition 28 (Divergence of a sequence to infinity)](#def-diverges-to-infinity)
- [Definition 29 (Non-decreasing sequence)](#def-non-decreasing)
- [Definition 30](#def-partial-sum)
- [Definition 31 (Infinite sum, series)](#def-infinite-sum)

Back to top

## References

\[1\]

Wikipedia contributors, “Polynomial — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Polynomial>

\[2\]

Wikipedia contributors, “Quadratic function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Quadratic_function>

\[3\]

Wikipedia contributors, “Parabola — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Parabola>

\[4\]

Wikipedia contributors, “Monomial — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Monomial>

\[5\]

Wikipedia contributors, “Polynomial expansion — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Polynomial_expansion>

\[6\]

Wiktionary contributors, “Expand — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/expand>

\[7\]

Wikipedia contributors, “Factorization — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Factorization>

\[8\]

Wiktionary contributors, “Factor — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/factor>

\[9\]

Wiktionary contributors, “Completing the square — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/completing_the_square>

\[10\]

Wikipedia contributors, “Completing the square — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Completing_the_square>

\[11\]

Wiktionary contributors, “Discriminant — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/discriminant>

\[12\]

Wikipedia contributors, “Discriminant — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Discriminant>

\[13\]

Wikipedia contributors, “Quadratic equation — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Quadratic_equation>

\[14\]

Wiktionary contributors, “Quadratic equation — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/quadratic_equation>

\[15\]

Wiktionary contributors, “Solution — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/solution>

\[16\]

Wikipedia contributors, “Equation solving — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Equation_solving>

\[17\]

Wikipedia contributors, “Quadratic formula — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Quadratic_formula>

\[18\]

Wikipedia contributors, “Even and odd functions — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Even_and_odd_functions>

\[19\]

Wikipedia contributors, “Affine transformation — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Affine_transformation>

\[20\]

Wikipedia contributors, “Slope — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Slope>

\[21\]

Wikipedia contributors, “Linear function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Linear_function>

\[22\]

Wikipedia contributors, “Limit of a sequence — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Limit_of_a_sequence>

\[23\]

Wikipedia contributors, “Series (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Series_(mathematics)>

\[24\]

Wikipedia contributors, “Monotone convergence theorem — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Monotone_convergence_theorem>
