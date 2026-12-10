# Polynomials, Affine Functions and Series

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-09 23:54:50 (PST)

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

# 2 Even and odd functions

> **NOTE:**
>
> **Definition 11 (Even function)** Let $D \subseteq \mathbb{R}$ be a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) that contains $-x$ whenever it contains $x$. An **[even function](https://en.wiktionary.org/wiki/even_function)** [\[5\]](#ref-wikipedia_even_odd_functions) is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : D \to \mathbb{R}$ that satisfies
>
> $$f(-x) = f(x)
> \tag{2}$$
>
> for every $x \in D$.

> **NOTE:**
>
> **Example 8 (The square function is even)** Let $f(x) = x^2$ for every $x \in \mathbb{R}$. For every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$,
>
> $$\begin{aligned}
> f(-x) &= (-x)^2 \\
> &= x^2 \\
> &= f(x),
> \end{aligned}
> \tag{3}$$
>
> so $f$ is an [even function](#def-even-function). [Figure 1](#fig-even-function-square) shows the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$, a [parabola](#def-parabola). Each [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, f(x))$ on the graph has a partner $(-x, f(x))$ at the same height, so reflecting the graph across the vertical axis leaves it unchanged.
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
> > [![The parabola y equals x squared for x from -2 to 2. Two filled dots mark the points (-1.5, 2.25) and (1.5, 2.25), joined by a dashed horizontal segment that the vertical axis cuts in half. A dotted vertical line marks the vertical axis, the mirror line of the graph.](algebra-polynomials_files/figure-html/even-function-square-plot-1.png)](algebra-polynomials_files/figure-html/even-function-square-plot-1.png "Figure 1: The graph of the even function f(x) = x^2. The points at x = -1.5 and x = 1.5 have the same height, 2.25, so the vertical axis (dotted) is a mirror line of the graph.")
> >
> > Figure 1: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [even function](#def-even-function) $f(x) = x^2$. The [points](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) at $x = -1.5$ and $x = 1.5$ have the same height, $2.25$, so the vertical axis (dotted) is a mirror line of the graph.

> **NOTE:**
>
> **Definition 12 (Odd function)** Let $D \subseteq \mathbb{R}$ be a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) that contains $-x$ whenever it contains $x$. An **[odd function](https://en.wiktionary.org/wiki/odd_function)** [\[5\]](#ref-wikipedia_even_odd_functions) is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : D \to \mathbb{R}$ that satisfies
>
> $$f(-x) = -f(x)
> \tag{4}$$
>
> for every $x \in D$.

> **NOTE:**
>
> **Example 9 (The cube function is odd)** Let $f(x) = x^3$ for every $x \in \mathbb{R}$. For every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$,
>
> $$\begin{aligned}
> f(-x) &= (-x)^3 \\
> &= -x^3 \\
> &= -f(x),
> \end{aligned}
> \tag{5}$$
>
> so $f$ is an [odd function](#def-odd-function). [Figure 2](#fig-odd-function-cube) shows the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$. Each [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, f(x))$ on the graph has a partner $(-x, -f(x))$, on the other side of the origin and at the same distance from it, so rotating the graph half a turn about the origin leaves it unchanged.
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
> > [![The curve y equals x cubed for x from -1.5 to 1.5. Two filled dots mark the points (-1.2, -1.728) and (1.2, 1.728), joined by a dashed segment whose midpoint is the origin. An open dot marks the origin.](algebra-polynomials_files/figure-html/odd-function-cube-plot-1.png)](algebra-polynomials_files/figure-html/odd-function-cube-plot-1.png "Figure 2: The graph of the odd function f(x) = x^3. The points at x = -1.2 and x = 1.2 have opposite heights, -1.728 and 1.728, and the dashed segment between them passes through the origin (open dot) at its midpoint.")
> >
> > Figure 2: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [odd function](#def-odd-function) $f(x) = x^3$. The [points](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) at $x = -1.2$ and $x = 1.2$ have opposite heights, $-1.728$ and $1.728$, and the dashed segment between them passes through the origin (open dot) at its midpoint.

> **NOTE:**
>
> **Example 10 (A function that is neither even nor odd)** Let $f(x) = x^2 + x$ for every $x \in \mathbb{R}$. At $x = 1$,
>
> $$\begin{aligned}
> f(-1) &= (-1)^2 + (-1) \\
> &= 0,
> \end{aligned}
> \tag{6}$$
>
> while $f(1) = 2$ and $-f(1) = -2$. So $f(-1)$ equals neither $f(1)$ nor $-f(1)$, and $f$ is neither an [even function](#def-even-function) nor an [odd function](#def-odd-function). One value of $x$ where the condition fails is enough, because each definition asks for its equation at every $x$ in the [domain](https://morrison-lab.github.io/mcs/functions.html#def-domain).

# 3 Affine and linear functions of one variable

> **NOTE:**
>
> **Definition 13 (Affine function of one variable)** A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f: \mathbb{R}\to \mathbb{R}$ is **affine** [\[6\]](#ref-wikipedia_affine_transformation) if there are numbers $m$ and $b$ such that
>
> $$f(x) = m x + b \quad \text{for all } x \in \mathbb{R}$$

> **NOTE:**
>
> **Definition 14 (Slope)** In the formula $f(x) = m x + b$ for an affine function $f$ ([Definition 13](#def-affine-function)), $m$ is called the **slope** of $f$ [\[7\]](#ref-wikipedia_slope).

> **NOTE:**
>
> **Definition 15 (Intercept, y-intercept)** The **intercept** (or **y-intercept**) of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f$ whose [domain](https://morrison-lab.github.io/mcs/functions.html#def-domain) contains $0$ is $f(0)$, the height at which the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ crosses the vertical axis.

> **NOTE:**
>
> **Definition 16 (Intercept term)** When a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) is written as [terms](algebra-sums.llms.md#def-term) added together, its **intercept term** is the [term](algebra-sums.llms.md#def-term) with no factor of the [input](https://morrison-lab.github.io/mcs/functions.html#def-argument). When every other term has a factor of the input, the intercept ([Definition 15](#def-intercept)) of the function is this term.

> **NOTE:**
>
> **Definition 17 (x-intercept)** An **x-intercept** of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f$ is an [input](https://morrison-lab.github.io/mcs/functions.html#def-argument) $x$ with $f(x) = 0$, a point where the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ crosses the horizontal axis. A function can have no x-intercept, one, or many.

> **NOTE:**
>
> *Remark 2* (Intercepts of an affine function). For an affine function $f(x) = m x + b$ ([Definition 13](#def-affine-function)):
>
> - the [intercept term](#def-intercept-term) is $b$,
> - the [intercept](#def-intercept) is $f(0) = b$,
> - if $m \ne 0$, the only [x-intercept](#def-x-intercept) is $-b / m$.

> **NOTE:**
>
> **Definition 18 (Linear function of one variable)** A function $f: \mathbb{R}\to \mathbb{R}$ is **linear** [\[8\]](#ref-wikipedia_linear_function) if it is affine ([Definition 13](#def-affine-function)) with intercept $0$; that is, if there is a number $m$ such that
>
> $$f(x) = m x \quad \text{for all } x \in \mathbb{R}$$

> **NOTE:**
>
> **Exercise 2 (When does a line pass through the origin?)** An [affine function](#def-affine-function) $f(x) = m x + b$ is fixed by its two numbers $m$ and $b$, such as $3 - x$ or $-x$.
>
> > **TIP:**
> >
> > The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of a function contains the [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, y)$ exactly when $y$ is the function’s output at $x$.
>
> For which values of $m$ and $b$ does the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f(x) = m x + b$ pass through the origin $(0, 0)$?

> **NOTE:**
>
> *Solution 2*. The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f(x) = m x + b$ passes through the origin exactly when $b = 0$, whatever $m$ is. The graph holds the origin when the output at $x = 0$ is $0$, and the output at $x = 0$ is $f(0) = m \cdot 0 + b = b$. So $-x$ passes through the origin, and $3 - x$ does not. The [intercept term](#def-intercept-term) $b$ moves the graph up or down, and the [slope](#def-slope) $m$ tilts it.

> **NOTE:**
>
> **Theorem 1 (Intercept and slope of an affine function)** Let $f(x) = m x + b$ be an affine function ([Definition 13](#def-affine-function)).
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
> && \text{(}\href{#def-affine-function}{\text{Definition~13}}\text{)}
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
> && \text{(}\href{#def-affine-function}{\text{Definition~13}}\text{)}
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
> **Example 11 (An affine function, and a linear one)** $f(x) = 2x + 3$ is affine with slope $2$ and intercept $3$. By [Theorem 1](#thm-affine-function-props), $f(0) = 3$, and each unit step in $x$ raises $f$ by $2$: for example, $f(1) = 5$ and $f(2) = 7$. Its intercept is not $0$, so it is not linear.
>
> $g(x) = -\tfrac{1}{2} x$ is affine with intercept $0$, so it is linear: $g(0) = 0$, and each unit step in $x$ lowers $g$ by $\tfrac{1}{2}$.

> **NOTE:**
>
> *Remark 3* (Elementary algebra calls $m x + b$ “linear”). Elementary algebra usually calls $f(x) = m x + b$ a *linear function*, because its graph is a straight line. This site calls that an affine function and keeps “linear” for the case $b = 0$, because that is the sense used in linear algebra, where a [linear map](https://morrison-lab.github.io/lads/linear-algebra-linear-maps.html#def-linear-map) must send $0$ to $0$ ([theorem](https://morrison-lab.github.io/lads/linear-algebra-linear-maps.html#thm-linear-map-zero)).

> **NOTE:**
>
> **Theorem 2 (The graph of an affine function passes through the origin exactly when its intercept term is zero)** Let $f(x) = m x + b$ be an [affine function](#def-affine-function). The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ contains the origin $(0, 0)$ [if and only if](https://morrison-lab.github.io/mcs/proof-writing.html#def-iff) its [intercept term](#def-intercept-term) $b$ is $0$:
>
> $$(0, 0) \in \text{graph of } f
> \iff b = 0
> \tag{7}$$

> **NOTE:**
>
> *Proof*. The first step uses the [definition of graph](https://morrison-lab.github.io/mcs/functions.html#def-graph):
>
> $$\begin{aligned}
> (0, 0) \in \text{graph of } f
> &\iff f(0) = 0
> && \text{(definition of graph)}
> \\&\iff b = 0
> && \text{(}\href{#thm-affine-function-props}{\text{Theorem~1}}\text{, part 1: } f(0) = b \text{)}
> \end{aligned}
> \tag{8}$$

> **NOTE:**
>
> **Example 12 (Which of two lines passes through the origin)**  
>
> The [affine function](#def-affine-function) $f(x) = -x$ has [intercept term](#def-intercept-term) $0$, so by [Theorem 2](#thm-affine-origin) its [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) passes through the origin: $f(0) = 0$. The affine function $g(x) = 3 - x$ has intercept term $3$, so its graph misses the origin: $g(0) = 3$.

> **NOTE:**
>
> **Theorem 3 (Changing the intercept term adds a constant to every output)** Let $f(x) = m x + b$ and $g(x) = m x + (b + \delta)$ be [affine functions](#def-affine-function) with the same [slope](#def-slope) $m$, whose [intercept terms](#def-intercept-term) differ by $\delta$. Then $g$ adds the constant $\delta$ to every output of $f$, that is, for every $x \in \mathbb{R}$,
>
> $$g(x) = f(x) + \delta
> \tag{9}$$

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
> \tag{10}$$

> **NOTE:**
>
> **Example 13 (A linear and an affine function with the same slope)** Take the [slope](#def-slope) $m = 2$ and compare the [linear function](#def-linear-function) $f(x) = 2x$, which has [intercept term](#def-intercept-term) $0$, with the [affine function](#def-affine-function) $g(x) = 2x + 1$, which has intercept term $1$. [Figure 3](#fig-affine-linear-same-slope) plots both. The chunk computes the two [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) on a grid of inputs, so the plot and the numbers quoted below come from the same arrays.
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
> > [![A plot of two parallel straight lines with slope 2. The lower line passes through the origin. The upper line is shifted up by one unit and crosses the vertical axis at 1, marked with a dot.](algebra-polynomials_files/figure-html/fig-affine-linear-same-slope-1.png)](algebra-polynomials_files/figure-html/fig-affine-linear-same-slope-1.png "Figure 3: A linear function (intercept term 0) and an affine function (intercept term 1) with the same slope 2. The affine line is the linear one shifted up by its intercept term, so it crosses the vertical axis at 1.")
> >
> > Figure 3: A linear function (intercept term 0) and an affine function (intercept term 1) with the same slope 2. The affine line is the linear one shifted up by its intercept term, so it crosses the vertical axis at 1.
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
> *Remark 4* (Changing the intercept term moves the graph up or down). By [Theorem 3](#thm-affine-intercept-shift), each [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(x, f(x))$ of the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ has the point $(x, f(x) + \delta)$ of the graph of $g$ in the same column, the vertical line through $x$:
>
> - **Above:** $\delta > 0$ puts that point directly above $(x, f(x))$.
> - **Below:** $\delta < 0$ puts that point directly below $(x, f(x))$.
>
> The graph of $g$ is therefore the graph of $f$ moved up or down by $\mathopen{}\left|\delta\right|\mathclose{}$, and both graphs keep the [slope](#def-slope) $m$.

# 4 Limits of sequences

> **NOTE:**
>
> **Definition 19 (Limit of a sequence)** A [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $L$ is the **limit** of a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $(a_n)$ of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) [\[9\]](#ref-wikipedia_limit_of_a_sequence), written $\lim_{n \to \infty} a_n = L$ or $a_n \to L$, if for every $\varepsilon> 0$ there is a natural number $N$ such that
>
> $$\mathopen{}\left|a_n - L\right|\mathclose{} < \varepsilon\quad \text{for every } n \ge N.$$

> **NOTE:**
>
> **Example 14 (The limit of a sequence)** $a_n = \frac{1}{n}$ has limit $0$. Given $\varepsilon> 0$, take $N$ to be any natural number larger than $\frac{1}{\varepsilon}$. For every $n \ge N$, $\mathopen{}\left|\frac{1}{n} - 0\right|\mathclose{} = \frac{1}{n} \le \frac{1}{N} < \varepsilon$. For example, with $\varepsilon= 0.01$, take $N = 101$: every $n \ge 101$ has $\frac{1}{n} \le \frac{1}{101} < 0.01$.

> **NOTE:**
>
> **Definition 20 (Convergent sequence (converges))** A sequence $(a_n)$ of real numbers **converges** to a real number $L$ if $L$ is its limit ([Definition 19](#def-sequence-limit)). A sequence that converges to some real number is **convergent**.

> **NOTE:**
>
> **Example 15 (A convergent sequence)** $a_n = \frac{1}{n}$ converges to $0$, because $0$ is its limit ([Example 14](#exm-sequence-limit)), so $a_n = \frac{1}{n}$ is convergent.

> **NOTE:**
>
> **Definition 21 (Divergent sequence (diverges))** A sequence that does not converge ([Definition 20](#def-convergent-sequence)) to any real number **diverges**, and a sequence that diverges is **divergent**.

> **NOTE:**
>
> **Example 16 (A divergent sequence)** $c_n = n$ diverges. For any real number $L$ and $\varepsilon= 1$, every $n > L + 1$ has $\mathopen{}\left|n - L\right|\mathclose{} > 1$, so no $N$ works. For example, with $L = 5$, every $n \ge 7$ has $\mathopen{}\left|n - 5\right|\mathclose{} \ge 2$. It diverges to $\infty$: for every real number $M$, every $n \ge N$ has $c_n = n > M$ when $N$ is a natural number larger than $M$.

> **NOTE:**
>
> **Definition 22 (Divergence of a sequence to infinity)** A [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $(a_n)$ of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) **diverges to** $\infty$, written $\lim_{n \to \infty} a_n = \infty$, if for every real number $M$ there is a natural number $N$ such that $a_n > M$ for every $n \ge N$.

# 5 Series

> **NOTE:**
>
> **Definition 23 (Non-decreasing sequence)** A [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $a_1, a_2, \ldots$ of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) or of [extended non-negative reals](https://morrison-lab.github.io/mcs/sets.html#def-extended-nonneg-reals) is **non-decreasing** if each term is at least as large as the one before it:
>
> $$a_n \le a_{n+1} \quad \text{for every } n \in \mathbb{N}$$

> **NOTE:**
>
> **Example 17 (Non-decreasing and not)**  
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
> **Definition 24**  
>
> #### Partial sum
>
> Let $a_1, a_2, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) or of [extended non-negative reals](https://morrison-lab.github.io/mcs/sets.html#def-extended-nonneg-reals). For each $n \in \mathbb{N}$, its $n$th **partial sum** [\[10\]](#ref-wikipedia_series_mathematics) is the [sum](algebra-sums.llms.md#def-summation) of its first $n$ terms:
>
> $$s_n \stackrel{\text{def}}{=}\sum_{i=1}^na_i = a_1 + \cdots + a_n$$

> **NOTE:**
>
> **Example 18 (Partial sums of halves)** For $a_i = 1/2^i$, the sequence $\frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \ldots$, the first three partial sums are $s_1 = \frac{1}{2}$,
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
> **Definition 25 (Infinite sum, series)** Let $a_1, a_2, \ldots$ be a sequence in $[0, \infty]$, with partial sums $s_n$ ([Definition 24](#def-partial-sum)). The **infinite sum** (also called a **series**) [\[10\]](#ref-wikipedia_series_mathematics) $\sum_{i=1}^{\infty} a_i$ is the limit of the partial sums:
>
> $$\sum_{i=1}^{\infty} a_i \stackrel{\text{def}}{=}\lim_{n \to \infty} s_n$$
>
> Here the limit is a real number when the partial sums are real numbers that [converge](algebra-polynomials.llms.md#def-convergent-sequence) to it, and it is $\infty$ when the partial sums [diverge to](algebra-polynomials.llms.md#def-diverges-to-infinity) $\infty$ or some partial sum is $\infty$. Sums with other index ranges, such as $\sum_{k=0}^{\infty} a_k$, are defined the same way.

> **NOTE:**
>
> **Example 19 (A finite and an infinite sum)**  
>
> - For $a_i = 1/2^i$, the partial sums $s_n = 1 - 1/2^n$ ([Example 18](#exm-partial-sum)) converge to $1$, because $1/2^n \to 0$. So $\sum_{i=1}^{\infty} 1/2^i = 1$.
> - For $a_i = 1$, the partial sums are $s_n = n$, which diverge to $\infty$. So $\sum_{i=1}^{\infty} 1 = \infty$.

> **NOTE:**
>
> **Lemma 1 (Sums of non-negative terms)** Let $a_1, a_2, \ldots$ be values in $[0, \infty]$, with partial sums $s_n$ ([Definition 24](#def-partial-sum)), where $x + \infty = \infty$ for every $x$ in $[0, \infty]$. Then the partial sums are [non-decreasing](#def-non-decreasing), $s_1 \le s_2 \le \cdots$, so their [limit](algebra-polynomials.llms.md#def-sequence-limit), the infinite sum $\sum_{i=1}^{\infty} a_i$ ([Definition 25](#def-infinite-sum)), always exists, and it is either a finite number or $\infty$.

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
> If some partial sum $s_N$ is $\infty$, then $s_n = \infty$ for every $n \ge N$, so the limit is $\infty$. Otherwise, the [partial sums](#def-partial-sum) form a [non-decreasing sequence](#def-non-decreasing) of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). If that [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) is [bounded above](algebra-convexity.llms.md#def-bounded-above), it [converges](algebra-polynomials.llms.md#def-convergent-sequence) to a finite number [\[11\]](#ref-wikipedia_monotone_convergence_theorem). If it is not bounded above, then for every number $M$ some $s_N$ exceeds $M$, and so does every later $s_n \ge s_N$; the limit is $\infty$.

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
- [Definition 11 (Even function)](#def-even-function)
- [Definition 12 (Odd function)](#def-odd-function)
- [Definition 13 (Affine function of one variable)](#def-affine-function)
- [Definition 14 (Slope)](#def-slope)
- [Definition 15 (Intercept, y-intercept)](#def-intercept)
- [Definition 16 (Intercept term)](#def-intercept-term)
- [Definition 17 (x-intercept)](#def-x-intercept)
- [Definition 18 (Linear function of one variable)](#def-linear-function)
- [Definition 19 (Limit of a sequence)](#def-sequence-limit)
- [Definition 20 (Convergent sequence (converges))](#def-convergent-sequence)
- [Definition 21 (Divergent sequence (diverges))](#def-divergent-sequence)
- [Definition 22 (Divergence of a sequence to infinity)](#def-diverges-to-infinity)
- [Definition 23 (Non-decreasing sequence)](#def-non-decreasing)
- [Definition 24](#def-partial-sum)
- [Definition 25 (Infinite sum, series)](#def-infinite-sum)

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

Wikipedia contributors, “Even and odd functions — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Even_and_odd_functions>

\[6\]

Wikipedia contributors, “Affine transformation — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Affine_transformation>

\[7\]

Wikipedia contributors, “Slope — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Slope>

\[8\]

Wikipedia contributors, “Linear function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Linear_function>

\[9\]

Wikipedia contributors, “Limit of a sequence — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Limit_of_a_sequence>

\[10\]

Wikipedia contributors, “Series (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Series_(mathematics)>

\[11\]

Wikipedia contributors, “Monotone convergence theorem — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Monotone_convergence_theorem>
