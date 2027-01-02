# Improper Integrals

Code

Published

Last modified: 2027-01-02 02:14:11 (PST)

# 1 Integrals up to infinity

> **NOTE:**
>
> **Definition 1 (Limit of a function at infinity)** Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is defined at every number past some number. A [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $L$ is the **limit at infinity** of $f$, denoted $\lim_{x \to \infty} f(x) = L$, if [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $\varepsilon> 0$ there is a number $N$ with [\[1\]](#ref-wikipedia_limit_of_a_function)
>
> $$f(x) \in {B_{\varepsilon}\mathopen{}\left(L\right)\mathclose{}}, \quad \forall x > N.
> \tag{1}$$
>
> So past $N$, every value of $f$ is less than $\varepsilon$ away from $L$.

> **NOTE:**
>
> **Example 1 (A curve that stays near its limit)** Let $f(x) = 1 - \text{e}^{-x}$. Its distance from $1$ is $\text{e}^{-x}$. For a positive number $\varepsilon< 1$, that distance is less than $\varepsilon$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $x$ past $N = -{\operatorname{log}\mathopen{}\left\{\varepsilon\right\}\mathclose{}}$. So [the limit at infinity](#def-limit-at-infinity) is $1$. [Figure 1](#fig-limit-at-infinity) shows the case $\varepsilon= 0.1$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > tolerance <- 0.1
> > x_bound <- -log(tolerance)
> > x_grid <- seq(
> >   0,
> >   6,
> >   by = 0.01
> > )
> > tibble::tibble(
> >   x = x_grid,
> >   height = 1 - exp(-x)
> > ) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "Value of f"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = height
> >   ) +
> >   ggplot2::annotate(
> >     geom = "rect",
> >     xmin = 0,
> >     xmax = 6,
> >     ymin = 1 - tolerance,
> >     ymax = 1 + tolerance,
> >     fill = "gray80"
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_vline(
> >     xintercept = x_bound,
> >     linetype = "dashed"
> >   )
> > ```
> >
> > Show code
> >
> > ``` python
> > import math
> >
> > import matplotlib.pyplot as plt
> >
> > tolerance = 0.1
> > x_bound = -math.log(tolerance)
> > x_grid = [step / 100 for step in range(601)]
> > heights = [1 - math.exp(-x) for x in x_grid]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.axhspan(1 - tolerance, 1 + tolerance, color="lightgray")
> > ax.plot(x_grid, heights, color="black")
> > ax.axvline(x_bound, color="black", linestyle="--")
> > ax.set_xlabel("Value of x")
> > ax.set_ylabel("Value of f")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![A curve rises from 0 at x = 0 toward 1 and flattens. A gray band covers heights from 0.9 to 1.1. The curve enters the band at a dashed vertical line near x = 2.3 and stays inside it.](calculus-improper-integrals_files/figure-html/limit-at-infinity-r-1.png)](calculus-improper-integrals_files/figure-html/limit-at-infinity-r-1.png "Figure 1: The function 1 - \text{e}^{-x}. To the right of the dashed mark, its values stay within 0.1 of 1 (gray band).")
> >
> > ## Python
> >
> > [![A curve rises from 0 at x = 0 toward 1 and flattens. A gray band covers heights from 0.9 to 1.1. The curve enters the band at a dashed vertical line near x = 2.3 and stays inside it.](calculus-improper-integrals_files/figure-html/limit-at-infinity-python-1.png)](calculus-improper-integrals_files/figure-html/limit-at-infinity-python-1.png "Figure 1: The function 1 - \text{e}^{-x}. To the right of the dashed mark, its values stay within 0.1 of 1 (gray band).")
> >
> > Figure 1: The [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $1 - \text{e}^{-x}$. To the right of the dashed mark, its values stay within $0.1$ of $1$ (gray band).

> **NOTE:**
>
> **Definition 2 (Improper integral to infinity)** Let $f$ be [integrable](calculus-integration.llms.md#def-integrable) on $[a, b]$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $b > a$. The **improper integral** of $f$ from $a$ to infinity is the [limit at infinity](#def-limit-at-infinity) of its [integrals](calculus-integration.llms.md#def-riemann-integral) from $a$ to $b$, when there is one [\[2, Sec. 8.8\]](#ref-larsonCalc11e), [\[3\]](#ref-wikipedia_improper_integral), [\[4\]](#ref-wiktionary_improper_integral):
>
> $$\int_a^\infty f(x) \, dx \stackrel{\text{def}}{=}\lim_{b \to \infty} \int_a^b f(x) \, dx
> \tag{2}$$
>
> When there is none, the improper integral does not exist.

> **NOTE:**
>
> **Example 2 (An unbounded region with area one)** [An antiderivative](calculus-integration.llms.md#thm-integral-rules) of $\frac{1}{x^2}$ is $-\frac{1}{x}$. So the [integral](calculus-integration.llms.md#def-riemann-integral) from $1$ to $b$ is $1 - \frac{1}{b}$, and [the improper integral](#def-improper-integral) is its [limit](#def-limit-at-infinity):
>
> $$\int_1^\infty \frac{1}{x^2} \, dx = 1
> \tag{3}$$
>
> [Figure 2](#fig-improper-integral) shows the region. It has no right end, and its [area](calculus-integration.llms.md#def-riemann-integral) is $1$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_grid <- seq(
> >   1,
> >   10,
> >   by = 0.01
> > )
> > tibble::tibble(
> >   x = x_grid,
> >   height = 1 / x^2
> > ) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "One over x squared"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = height
> >   ) +
> >   ggplot2::geom_area(fill = "gray75") +
> >   ggplot2::geom_line()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > x_grid = [step / 100 for step in range(100, 1001)]
> > heights = [1 / x**2 for x in x_grid]
> >
> > fig, ax = plt.subplots(figsize=(6, 3), layout="constrained")
> > ax.fill_between(x_grid, heights, color="lightgray")
> > ax.plot(x_grid, heights, color="black")
> > ax.set_xlabel("Value of x")
> > ax.set_ylabel("One over x squared")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![The curve of one over x squared falls from 1 at x = 1 toward zero. The region below it is shaded from x = 1 to the right edge of the plot, where it is very thin.](calculus-improper-integrals_files/figure-html/improper-integral-r-3.png)](calculus-improper-integrals_files/figure-html/improper-integral-r-3.png "Figure 2: The region under \frac{1}{x^2} to the right of x = 1. It goes on past the right edge of the plot.")
> >
> > ## Python
> >
> > [![The curve of one over x squared falls from 1 at x = 1 toward zero. The region below it is shaded from x = 1 to the right edge of the plot, where it is very thin.](calculus-improper-integrals_files/figure-html/improper-integral-python-1.png)](calculus-improper-integrals_files/figure-html/improper-integral-python-1.png "Figure 2: The region under \frac{1}{x^2} to the right of x = 1. It goes on past the right edge of the plot.")
> >
> > Figure 2: The region under $\frac{1}{x^2}$ to the right of $x = 1$. It goes on past the right edge of the plot.

> **NOTE:**
>
> **Theorem 1 (The area under a negative power is finite exactly when it falls faster than one over the variable)** Let $p$ be a positive number. Then the [improper integral](#def-improper-integral) of $x^{-p}$ from $1$ to infinity [exists](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-existential-quantifier) [if and only if](https://morrison-lab.github.io/mcs/chapters/propositional-logic.html#def-iff) $p > 1$. In that case, it is the [reciprocal](https://morrison-lab.github.io/mcs/chapters/sets.html#def-reciprocal) of $p - 1$ [\[2, Theorem 8.7\]](#ref-larsonCalc11e):
>
> $$\int_1^\infty x^{-p} \, dx = \frac{1}{p - 1}
> \tag{4}$$

> **NOTE:**
>
> *Proof*.
>
> - **For** $p = 1$: the [integral](calculus-integration.llms.md#def-riemann-integral) from $1$ to $b$ is ${\operatorname{log}\mathopen{}\left\{b\right\}\mathclose{}}$. It has no [upper bound](algebra-convexity.llms.md#def-upper-bound).
>
> - **For** $p \ne 1$: [an antiderivative](calculus-integration.llms.md#thm-integral-rules) gives
>
>   $$\int_1^b x^{-p} \, dx = \frac{1 - b^{1 - p}}{p - 1}.
>   \tag{5}$$
>
>   - If $p > 1$, then $b^{1 - p}$ goes to zero, which leaves $\frac{1}{p - 1}$.
>   - If $p < 1$, then $b^{1 - p}$ has no upper bound.

> **NOTE:**
>
> **Example 3 (One area levels off and the other keeps growing)** From $1$ to $b$, the [area](calculus-integration.llms.md#def-riemann-integral) under $\frac{1}{x^2}$ is $1 - \frac{1}{b}$. The one under $\frac{1}{x}$ is ${\operatorname{log}\mathopen{}\left\{b\right\}\mathclose{}}$. [Figure 3](#fig-improper-power) draws both for $b$ up to $20$. [The first has a limit, and the second has none](#thm-improper-power).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > b_grid <- seq(
> >   1,
> >   20,
> >   by = 0.05
> > )
> > integrand_names <- c("one over x squared", "one over x")
> > integrand_rows <- tibble::tibble(integrand = integrand_names)
> > tibble::tibble(b = b_grid) |>
> >   dplyr::cross_join(integrand_rows) |>
> >   dplyr::mutate(
> >     area = dplyr::if_else(
> >       integrand == "one over x",
> >       log(b),
> >       1 - 1 / b
> >     ),
> >     integrand = factor(integrand, levels = integrand_names)
> >   ) |>
> >   labelled::set_variable_labels(
> >     b = "Upper limit b",
> >     area = "Area from 1 to b",
> >     integrand = "Area under"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = b,
> >     y = area,
> >     linetype = integrand
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import math
> >
> > import matplotlib.pyplot as plt
> >
> > b_grid = [step / 20 for step in range(20, 401)]
> > square_areas = [1 - 1 / b for b in b_grid]
> > log_areas = [math.log(b) for b in b_grid]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.plot(b_grid, square_areas, color="black", label="one over x squared")
> > ax.plot(b_grid, log_areas, "--", color="black", label="one over x")
> > ax.set_xlabel("Upper limit b")
> > ax.set_ylabel("Area from 1 to b")
> > fig.legend(loc="outside lower center", ncols=2)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two curves start at 0 when b is 1. The solid curve, for one over x squared, flattens just below 1. The dashed curve, for one over x, passes 1 near b = 2.7 and is near 3 at b = 20, still rising.](calculus-improper-integrals_files/figure-html/improper-power-r-3.png)](calculus-improper-integrals_files/figure-html/improper-power-r-3.png "Figure 3: The area under \frac{1}{x^2} (solid) and under \frac{1}{x} (dashed) from 1 to b.")
> >
> > ## Python
> >
> > [![Two curves start at 0 when b is 1. The solid curve, for one over x squared, flattens just below 1. The dashed curve, for one over x, passes 1 near b = 2.7 and is near 3 at b = 20, still rising.](calculus-improper-integrals_files/figure-html/improper-power-python-1.png)](calculus-improper-integrals_files/figure-html/improper-power-python-1.png "Figure 3: The area under \frac{1}{x^2} (solid) and under \frac{1}{x} (dashed) from 1 to b.")
> >
> > Figure 3: The [area](calculus-integration.llms.md#def-riemann-integral) under $\frac{1}{x^2}$ (solid) and under $\frac{1}{x}$ (dashed) from $1$ to $b$.

> **NOTE:**
>
> **Theorem 2 (An improper integral exists when a larger one does)** Let $f$ and $g$ be two [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that are [integrable](calculus-integration.llms.md#def-integrable) on $[a, b]$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $b > a$. Let no value of $f$ be negative or larger than the value of $g$ at the same number. If $g$ has an [improper integral](#def-improper-integral) from $a$ to infinity, then $f$ has one that is at most as large:
>
> $$\int_a^\infty f(x) \, dx \le \int_a^\infty g(x) \, dx
> \tag{6}$$

> **NOTE:**
>
> *Proof*. Let $A(b)$ be the [integral](calculus-integration.llms.md#def-riemann-integral) of $f$ from $a$ to $b$. No value of $f$ is negative, so $A(b)$ never falls as $b$ grows. It is at most the [improper integral](#def-improper-integral) of $g$. So [its values have a least upper bound](algebra-convexity.llms.md#thm-completeness) $L$, which is at most that integral too.
>
> Take $\varepsilon> 0$. Some value $A(c)$ is more than $L - \varepsilon$, because $L - \varepsilon$ is not an [upper bound](algebra-convexity.llms.md#def-upper-bound). Every later value is between $A(c)$ and $L$. So $L$ is the [limit at infinity](#def-limit-at-infinity) of $A(b)$.

> **NOTE:**
>
> **Example 4 (The bell curve has a finite area)**
>
> No [formula](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-closed-form-expression) built from the usual [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) is an [antiderivative](calculus-integration.llms.md#def-antiderivative) of $\text{e}^{-x^2}$. For $x \ge 1$, its values are at most $\text{e}^{-x}$, because $x^2 \ge x$ there. The [improper integral](#def-improper-integral) of $\text{e}^{-x}$ from $1$ to infinity is $\text{e}^{-1}$. So [the one for the bell curve exists](#thm-improper-comparison):
>
> $$\int_1^\infty \text{e}^{-x^2} \, dx \le \text{e}^{-1}
> \tag{7}$$

> **NOTE:**
>
> **Exercise 1 (Improper Gaussian-kernel integral)** Adapted from Miller [\[5\]](#ref-problifesavercalc), Question 1.1.39.
>
> Evaluate the improper integral:
>
> $$\int_0^\infty x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{4}\right\}\mathclose{}}\,dx$$

> **NOTE:**
>
> *Solution 1*. Let $u = x^2/4$. Then $du = \frac{x}{2}\,dx$, so $x\,dx = 2\,du$.
>
> Limits:
>
> - As $x \to 0$: $u \to 0$.
> - As $x \to \infty$: $u \to \infty$.
>
> Substitute:
>
> $$\begin{aligned}
> \int_0^\infty x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{4}\right\}\mathclose{}}\,dx
> &= 2\int_0^\infty e^{-u}\,du \\
> &= 2\mathopen{}\left[-e^{-u}\right]\mathclose{}_0^\infty \\
> &= 2\mathopen{}\left(0 - (-1)\right)\mathclose{} \\
> &= 2
> \end{aligned}$$
>
> *Remark:* Integrals of this structure arise directly in calculating moments and normalization constants for Gaussian and Rayleigh probability distributions.

# 2 Integrals over the whole line

> **NOTE:**
>
> **Definition 3 (Integral over the real line)** Let $f$ be [integrable](calculus-integration.llms.md#def-integrable) on every [closed interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-closed-interval). The **integral over the real line** of $f$ is the [sum](algebra-sums.llms.md#def-summation) of two [improper integrals](#def-improper-integral), one for each side of zero, when both exist [\[2, Sec. 8.8\]](#ref-larsonCalc11e), [\[3\]](#ref-wikipedia_improper_integral):
>
> $$\int_{-\infty}^\infty f(x) \, dx \stackrel{\text{def}}{=}\int_0^\infty f(-x) \, dx + \int_0^\infty f(x) \, dx
> \tag{8}$$

> **NOTE:**
>
> **Example 5 (Two infinite areas do not cancel out)** Let $f(x) = \frac{x}{1 + x^2}$. It is an [odd function](algebra-polynomials.llms.md#def-odd-function), so [its integral from](calculus-ftc.llms.md#thm-integral-odd-function) $-b$ to $b$ is zero [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $b$. Its [integral over the real line](#def-improper-integral-real-line) still does not exist. The part from $0$ to $b$ is $\frac{1}{2} {\operatorname{log}\mathopen{}\left\{1 + b^2\right\}\mathclose{}}$, which has no [upper bound](algebra-convexity.llms.md#def-upper-bound). The [limit](#def-limit-at-infinity) would also depend on how the two ends move:
>
> $$\int_{-b}^{2b} f(x) \, dx = \frac{1}{2} {\operatorname{log}\mathopen{}\left\{\frac{1 + 4 b^2}{1 + b^2}\right\}\mathclose{}}
> \tag{9}$$
>
> With the right end twice as far out, it is ${\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}$ rather than zero. [Figure 4](#fig-improper-integral-real-line) shows the two [areas](calculus-integration.llms.md#def-riemann-integral).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_grid <- seq(
> >   -10,
> >   10,
> >   by = 0.02
> > )
> > tibble::tibble(
> >   x = x_grid,
> >   height = x / (1 + x^2)
> > ) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "Value of f"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = height
> >   ) +
> >   ggplot2::geom_area(fill = "gray75") +
> >   ggplot2::geom_line()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > x_grid = [step / 50 for step in range(-500, 501)]
> > heights = [x / (1 + x**2) for x in x_grid]
> >
> > fig, ax = plt.subplots(figsize=(6, 3), layout="constrained")
> > ax.fill_between(x_grid, heights, color="lightgray")
> > ax.plot(x_grid, heights, color="black")
> > ax.set_xlabel("Value of x")
> > ax.set_ylabel("Value of f")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![A curve through the origin. To the right of zero it rises to one half at x = 1 and then falls slowly toward zero. To the left it is the same curve turned upside down. Both regions between the curve and zero are shaded, and neither closes.](calculus-improper-integrals_files/figure-html/improper-integral-real-line-r-3.png)](calculus-improper-integrals_files/figure-html/improper-integral-real-line-r-3.png "Figure 4: The function \frac{x}{1 + x^2} from -10 to 10.")
> >
> > ## Python
> >
> > [![A curve through the origin. To the right of zero it rises to one half at x = 1 and then falls slowly toward zero. To the left it is the same curve turned upside down. Both regions between the curve and zero are shaded, and neither closes.](calculus-improper-integrals_files/figure-html/improper-integral-real-line-python-1.png)](calculus-improper-integrals_files/figure-html/improper-integral-real-line-python-1.png "Figure 4: The function \frac{x}{1 + x^2} from -10 to 10.")
> >
> > Figure 4: The [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $\frac{x}{1 + x^2}$ from $-10$ to $10$.

# 3 Unbounded functions

> **NOTE:**
>
> **Definition 4 (Improper integral at an end where the function is not bounded)** Let $f$ be [integrable](calculus-integration.llms.md#def-integrable) on $[c, b]$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $c$ strictly between $a$ and $b$. Let $f$ not be [bounded](algebra-convexity.llms.md#def-bounded) near $a$. The **improper integral at** $a$ is the [right-hand limit](calculus-derivatives.llms.md#def-right-hand-limit) of the [integrals](calculus-integration.llms.md#def-riemann-integral) from $c$ to $b$, when there is one [\[2, Sec. 8.8\]](#ref-larsonCalc11e), [\[3\]](#ref-wikipedia_improper_integral):
>
> $$\int_a^b f(x) \, dx \stackrel{\text{def}}{=}\lim_{c \to a^+} \int_c^b f(x) \, dx
> \tag{10}$$

> **NOTE:**
>
> **Example 6 (An infinitely tall region with a finite area)**
>
> Let $f(x) = x^{-1/2}$. Its values have no [upper bound](algebra-convexity.llms.md#def-upper-bound) near zero. [An antiderivative](calculus-integration.llms.md#thm-integral-rules) is $2 \sqrt{x}$. So the [integral](calculus-integration.llms.md#def-riemann-integral) from $c$ to $1$ is $2 - 2\sqrt{c}$, and [the improper integral](#def-improper-integral-open-end) is the [right-hand limit](calculus-derivatives.llms.md#def-right-hand-limit) at zero:
>
> $$\int_0^1 \frac{1}{\sqrt{x}} \, dx = 2
> \tag{11}$$

# 4 Parts rule up to infinity

> **NOTE:**
>
> **Theorem 3 (Integration by parts holds up to infinity when its two pieces have limits)** Let $u$ and $v$ be two [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) whose [derivatives](calculus-derivatives.llms.md#def-derivative) are [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $b > a$. Let $u(x)\, v(x)$ have the [limit at infinity](#def-limit-at-infinity) $L$. Let $u' v$ have an [improper integral](#def-improper-integral) from $a$ to infinity. Then $u v'$ has one too, equal to $L$ minus the product at $a$ and minus that [integral](#def-improper-integral):
>
> $$\begin{aligned}
> &\int_a^\infty u(x)\, v'(x) \, dx
> \\
> &\quad = L - u(a)\, v(a) - \int_a^\infty u'(x)\, v(x) \, dx
> \end{aligned}
> \tag{12}$$

> **NOTE:**
>
> *Proof*. [Integrate by parts](calculus-substitution-parts.llms.md#thm-integration-by-parts) from $a$ to $b$, and take the [limit at infinity](#def-limit-at-infinity) of each term.

> **NOTE:**
>
> **Example 7 (An exponential factor makes the area under a growing line finite)**
>
> Let $u(x) = x$ and let $v(x) = -\text{e}^{-x}$. Their product goes to zero, because the [exponential function](algebra-exponentials.llms.md#def-exponential-function) grows faster than $x$. So [integration by parts](#thm-improper-by-parts) gives
>
> $$\begin{aligned}
> \int_0^\infty x \text{e}^{-x} \, dx
> &= 0 - 0 + \int_0^\infty \text{e}^{-x} \, dx
> \\
> &= 1
> \end{aligned}
> \tag{13}$$

# 5 The gamma function

> **NOTE:**
>
> **Definition 5 (Gamma function)** The **gamma function** $\Gamma$ is the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) defined for each $s > 0$ by:
>
> $$\Gamma(s) \stackrel{\text{def}}{=}\int_0^\infty u^{s - 1} \text{e}^{-u} \, du \tag{14}$$
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > s_values <- seq(0.2, 4.5, length.out = 401)
> > gamma_values <- gamma(s_values)
> > curve <- tibble::tibble(s = s_values, gamma = gamma_values)
> >
> > curve |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = s, y = gamma) +
> >   ggplot2::geom_line() +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![The graph of the gamma function for s from 0.2 to 4.5. The curve starts high near s = 0.2, falls to a minimum of about 0.89 near s = 1.46, passes through the points (1, 1) and (2, 1), and then rises steeply, reaching 6 at s = 4.](calculus-improper-integrals_files/figure-html/gamma-function-plot-3.png)](calculus-improper-integrals_files/figure-html/gamma-function-plot-3.png "Figure 5: The graph of the gamma function \Gamma on [0.2, 4.5].")
> >
> > Figure 5: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [gamma function](#def-gamma-function) $\Gamma$ on $[0.2, 4.5]$.

> **NOTE:**
>
> **Example 8 (The gamma function at 1)** At $s = 1$, the [gamma function](#def-gamma-function) is an [improper integral to infinity](#def-improper-integral). Its value is $1$:
>
> $$\begin{aligned}
> \Gamma(1)
> &= \int_0^\infty u^{1 - 1} \text{e}^{-u} \, du
> && (s = 1) \\
> &= \int_0^\infty u^{0} \text{e}^{-u} \, du
> && (1 - 1 = 0) \\
> &= \int_0^\infty \text{e}^{-u} \, du
> && (u^{0} = 1) \\
> &= \lim_{b \to \infty} \int_0^b \text{e}^{-u} \, du
> && (\text{definition}) \\
> &= \lim_{b \to \infty} \mathopen{}\left[-\text{e}^{-u}\right]\mathclose{}_0^b
> && (\text{antiderivative}) \\
> &= \lim_{b \to \infty} \mathopen{}\left(-\text{e}^{-b} + \text{e}^{0}\right)\mathclose{}
> && (\text{evaluation}) \\
> &= \lim_{b \to \infty} \mathopen{}\left(1 - \text{e}^{-b}\right)\mathclose{}
> && (\text{e}^{0} = 1) \\
> &= 1
> && (\text{e}^{-b} \to 0)
> \end{aligned}
> \tag{15}$$
>
> [Figure 5](#fig-gamma-function) shows this value: the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $\Gamma$ passes through $(1, 1)$.

> **NOTE:**
>
> *Remark 1* (The gamma integral can be improper at both ends). Every value of the [gamma function](#def-gamma-function) is an [improper integral to infinity](#def-improper-integral). For $s < 1$, the values $u^{s - 1}$ have no [upper bound](algebra-convexity.llms.md#def-upper-bound) near zero either. The part from $0$ to $1$ is then an [improper integral at](#def-improper-integral-open-end) $0$.

> **NOTE:**
>
> **Theorem 4 (The gamma function at one more is its argument times its value)** Let $s$ be a positive number. Then the [gamma function](#def-gamma-function) at $s + 1$ is $s$ times its value at $s$ [\[6\]](#ref-wikipedia_gamma_function):
>
> $$\Gamma(s + 1) = s\, \Gamma(s)
> \tag{16}$$

> **NOTE:**
>
> *Proof*. [Integrate by parts](calculus-substitution-parts.llms.md#thm-integration-by-parts) from $c$ to $b$, with $0 < c$ and $c < b$:
>
> $$\int_c^b u^s \text{e}^{-u} \, du = \mathopen{}\left[-u^s \text{e}^{-u}\right]\mathclose{}_c^b + s \int_c^b u^{s - 1} \text{e}^{-u} \, du
> \tag{17}$$
>
> The bracket goes to zero at both ends:
>
> - **As** $c$ falls to zero: $c^s$ goes to zero.
> - **As** $b$ grows: let $n$ be a [positive integer](https://morrison-lab.github.io/mcs/chapters/sets.html#def-positive-integer) larger than $s$. Every term of [the Taylor series of](calculus-taylor-series.llms.md#def-taylor-series) $\text{e}^{b}$ is positive, so $\text{e}^{b}$ is more than $\frac{b^n}{n!}$. So $b^s \text{e}^{-b}$ is less than $n!\, b^{s - n}$, which goes to zero.
>
> The two [integrals](calculus-integration.llms.md#def-riemann-integral) go to $\Gamma(s + 1)$ and $\Gamma(s)$.

> **NOTE:**
>
> **Example 9 (The gamma function extends the factorial)**
>
> [The gamma function is](#exm-gamma-function-one) $1$ at $1$. So [the recurrence](#thm-gamma-recurrence) gives
>
> - $\Gamma(2) = 1$,
> - $\Gamma(3) = 2 \cdot 1$,
> - $\Gamma(4) = 3 \cdot 2 \cdot 1$.
>
> [For every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) [positive integer](https://morrison-lab.github.io/mcs/chapters/sets.html#def-positive-integer) $n$, the value at $n + 1$ is the [factorial](https://morrison-lab.github.io/mcs/chapters/growth-rates.html#def-factorial) of $n$, by [induction](https://morrison-lab.github.io/mcs/chapters/induction.html#def-proof-by-induction) on the recurrence:
>
> $$\Gamma(n + 1) = n!
> \tag{18}$$

# Definitions on this page

- [Definition 1 (Limit of a function at infinity)](#def-limit-at-infinity)
- [Definition 2 (Improper integral to infinity)](#def-improper-integral)
- [Definition 3 (Integral over the real line)](#def-improper-integral-real-line)
- [Definition 4 (Improper integral at an end where the function is not bounded)](#def-improper-integral-open-end)
- [Definition 5 (Gamma function)](#def-gamma-function)

Back to top

## References

\[1\]

Wikipedia contributors, “Limit of a function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Limit_of_a_function>

\[2\]

R. Larson and B. H. Edwards, *Calculus*, 11th ed. Boston, MA: Cengage Learning, 2018. Available: <https://www.cengage.com/c/calculus-11e-larson/>

\[3\]

Wikipedia contributors, “Improper integral — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Improper_integral>

\[4\]

Wiktionary contributors, “Improper integral — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/improper_integral>

\[5\]

S. J. Miller, *The probability lifesaver: Calculus review problems*. 2016. Available: <https://web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/index.htm#:~:text=http%3A//web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/supplementalchap_calcreview.pdf>

\[6\]

Wikipedia contributors, “Gamma function — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Gamma_function>
