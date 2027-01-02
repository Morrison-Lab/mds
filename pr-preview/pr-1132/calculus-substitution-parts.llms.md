# Substitution and Integration by Parts

Code

Published

Last modified: 2027-01-01 19:04:41 (PST)

# 1 Limits in either order

> **NOTE:**
>
> **Definition 1 (Reversed limits of integration)** Let $f$ be [integrable](calculus-integration.llms.md#def-integrable) on $[a, b]$. The [integral](calculus-integration.llms.md#def-riemann-integral) of $f$ with **reversed limits**, from $b$ down to $a$, is minus the integral from $a$ to $b$ [\[1\]](#ref-wikipedia_integral), [\[2, Sec. 4.3\]](#ref-larsonCalc11e):
>
> $$\int_b^a f(x) \, dx \stackrel{\text{def}}{=}-\int_a^b f(x) \, dx
> \tag{1}$$
>
> The integral from $a$ to $a$ is zero.

> **NOTE:**
>
> **Example 1 (An integral from two down to zero)**
>
> The [integral](calculus-integration.llms.md#def-riemann-integral) of $2x$ from $0$ to $2$ is the net [change](algebra-basics.llms.md#def-signed-difference) in $x^2$, which is $4$. With [reversed limits](#def-reversed-limits), it is $-4$:
>
> $$\int_2^0 2x \, dx = -4
> \tag{2}$$
>
> The net change in $x^2$ from $x = 2$ to $x = 0$ is the same number.

> **NOTE:**
>
> **Lemma 1 (The integral is the net change in an antiderivative for limits in either order)** Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on a closed interval](calculus-integration.llms.md#def-continuous-on-interval). Let $F$ be an [antiderivative](calculus-integration.llms.md#def-antiderivative) of $f$ there. Let $a$ and $b$ be two numbers in that [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval), in either order. Then the [integral](calculus-integration.llms.md#def-riemann-integral) from $a$ to $b$ is the net [change](algebra-basics.llms.md#def-signed-difference) in $F$:
>
> $$\int_a^b f(x) \, dx = F(b) - F(a)
> \tag{3}$$

> **NOTE:**
>
> *Proof*.
>
> - **For** $a < b$: [the second part of the fundamental theorem](calculus-ftc.llms.md#thm-ftc-part2) says so.
> - **For** $a = b$: both sides are zero.
> - **For** $a > b$: the theorem gives $F(a) - F(b)$ for the [integral](calculus-integration.llms.md#def-riemann-integral) from $b$ to $a$. [Reversing the limits](#def-reversed-limits) reverses its sign.

> **NOTE:**
>
> **Example 2 (A negative integral of a positive function)**
>
> The [exponential function](algebra-exponentials.llms.md#def-exponential-function) is its own [antiderivative](calculus-integration.llms.md#def-antiderivative). So [the integral from one down to zero](#lem-ftc-any-order) is negative:
>
> $$\int_1^0 \text{e}^{x} \, dx = 1 - \text{e}^{1}
> \tag{4}$$

# 2 Substitution rule

> **NOTE:**
>
> **Theorem 1 (Substitution rule: an integral over the variable equals one over the inner function)** Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) whose [derivative](calculus-derivatives.llms.md#def-derivative) $g'$ is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$. Let $f$ be a function that is continuous on an [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) that holds every value of $g$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $f(g(x))\, g'(x)$ from $a$ to $b$ is the integral of $f$ from $g(a)$ to $g(b)$ [\[2, Theorem 4.15\]](#ref-larsonCalc11e), [\[3\]](#ref-wikipedia_integration_by_substitution):
>
> $$\int_a^b f(g(x)) \, g'(x) \, dx = \int_{g(a)}^{g(b)} f(u) \, du
> \tag{5}$$

> **NOTE:**
>
> *Proof*. [The function](calculus-mean-value-theorem.llms.md#thm-extreme-value-interval) $g$ has a smallest value $m$ and a largest value $M$. If $m = M$, then $g$ is a [constant function](algebra-polynomials.llms.md#def-constant-function), and both sides are zero.
>
> Otherwise, $f$ has an antiderivative $F$ on $[m, M]$. By the [chain rule](calculus-derivatives.llms.md#thm-chain-rule), the [derivative](calculus-derivatives.llms.md#def-derivative) of $F(g(x))$ is $f(g(x))\, g'(x)$. So [the left side is its net change](calculus-ftc.llms.md#thm-ftc-part2):
>
> $$\int_a^b f(g(x)) \, g'(x) \, dx = F(g(b)) - F(g(a))
> \tag{6}$$
>
> [The right side is the same number](#lem-ftc-any-order).

> **NOTE:**
>
> **Example 3 (The inner function may fall and then rise)** Take the [integral](calculus-integration.llms.md#def-riemann-integral) of $\frac{2x}{1 + x^2}$ from $-1$ to $2$. Let $u = x^2$, with [derivative](calculus-derivatives.llms.md#def-derivative) $2x$. It falls from $1$ to $0$, and then rises to $4$. [The substitution rule](#thm-substitution-rule) uses only its values at the two ends:
>
> $$\begin{aligned}
> \int_{-1}^{2} \frac{2x}{1 + x^2} \, dx
> &= \int_1^4 \frac{1}{1 + u} \, du
> \\
> &= {\operatorname{log}\mathopen{}\left\{5\right\}\mathclose{}} - {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}
> \end{aligned}
> \tag{7}$$
>
> [Figure 1](#fig-substitution) shows why the fall does no harm. On the left, the areas from $x = -1$ to $x = 1$ have opposite signs and add up to zero. What remains is the area from $x = 1$ to $x = 2$, where $u$ goes from $1$ to $4$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > panel_names <- c("integral over x", "integral over u")
> > x_grid <- seq(
> >   -1,
> >   2,
> >   by = 0.01
> > )
> > u_grid <- seq(
> >   1,
> >   4,
> >   by = 0.01
> > )
> > over_x <- tibble::tibble(
> >   panel = panel_names[[1]],
> >   value = x_grid
> > )
> > over_u <- tibble::tibble(
> >   panel = panel_names[[2]],
> >   value = u_grid
> > )
> > over_x |>
> >   dplyr::bind_rows(over_u) |>
> >   dplyr::mutate(
> >     height = dplyr::if_else(
> >       panel == "integral over x",
> >       2 * value / (1 + value^2),
> >       1 / (1 + value)
> >     ),
> >     panel = factor(panel, levels = panel_names)
> >   ) |>
> >   labelled::set_variable_labels(
> >     value = "Value of x (left) or u (right)",
> >     height = "Height of the integrand"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = value,
> >     y = height
> >   ) +
> >   ggplot2::geom_area(fill = "gray70") +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_hline(yintercept = 0) +
> >   ggplot2::facet_wrap(
> >     facets = "panel",
> >     scales = "free_x"
> >   )
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > x_grid = [step / 100 for step in range(-100, 201)]
> > u_grid = [step / 100 for step in range(100, 401)]
> > x_heights = [2 * x / (1 + x**2) for x in x_grid]
> > u_heights = [1 / (1 + u) for u in u_grid]
> >
> > fig, (x_ax, u_ax) = plt.subplots(
> >     ncols=2, sharey=True, figsize=(7, 3.5), layout="constrained"
> > )
> > x_ax.fill_between(x_grid, x_heights, color="lightgray")
> > x_ax.plot(x_grid, x_heights, color="black")
> > x_ax.axhline(0, color="black", linewidth=0.8)
> > x_ax.set_title("integral over x")
> > x_ax.set_xlabel("Value of x")
> > x_ax.set_ylabel("Height of the integrand")
> > u_ax.fill_between(u_grid, u_heights, color="lightgray")
> > u_ax.plot(u_grid, u_heights, color="black")
> > u_ax.axhline(0, color="black", linewidth=0.8)
> > u_ax.set_title("integral over u")
> > u_ax.set_xlabel("Value of u")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two shaded regions. On the left, a curve over x from -1 to 2 is below zero up to x = 0 and above zero after it, with equal areas on the two sides of zero up to x = 1. On the right, a falling curve over u from 1 to 4 is above zero.](calculus-substitution-parts_files/figure-html/substitution-r-1.png)](calculus-substitution-parts_files/figure-html/substitution-r-1.png "Figure 1: The integrands \frac{2x}{1 + x^2} (left) and \frac{1}{1 + u} (right), where u = x^2. The shaded areas, counted as negative below zero, have the same total.")
> >
> > ## Python
> >
> > [![Two shaded regions. On the left, a curve over x from -1 to 2 is below zero up to x = 0 and above zero after it, with equal areas on the two sides of zero up to x = 1. On the right, a falling curve over u from 1 to 4 is above zero.](calculus-substitution-parts_files/figure-html/substitution-python-1.png)](calculus-substitution-parts_files/figure-html/substitution-python-1.png "Figure 1: The integrands \frac{2x}{1 + x^2} (left) and \frac{1}{1 + u} (right), where u = x^2. The shaded areas, counted as negative below zero, have the same total.")
> >
> > Figure 1: The [integrands](calculus-integration.llms.md#def-integrand) $\frac{2x}{1 + x^2}$ (left) and $\frac{1}{1 + u}$ (right), where $u = x^2$. The shaded areas, counted as negative below zero, have the same total.

> **NOTE:**
>
> **Exercise 1 (Substitution leading to a natural logarithm)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.36.
>
> Evaluate the integral:
>
> $$\int_0^1 \frac{x}{1 + x^2}\,dx$$

> **NOTE:**
>
> *Solution 1*. Let $u = 1 + x^2$. Then $du = 2x\,dx$, so $x\,dx = \frac{1}{2}du$.
>
> Transform the limits of integration:
>
> - When $x = 0$:
>
>   $$\begin{aligned}
>   u &= 1 + 0^2 \\
>   &= 1.
>   \end{aligned}$$
>
> - When $x = 1$:
>
>   $$\begin{aligned}
>   u &= 1 + 1^2 \\
>   &= 2.
>   \end{aligned}$$
>
> Applying the substitution:
>
> $$\begin{aligned}
> \int_0^1 \frac{x}{1 + x^2}\,dx
> &= \frac{1}{2}\int_1^2 \frac{du}{u} \\
> &= \frac{1}{2}\mathopen{}\left[\log u\right]\mathclose{}_1^2 \\
> &= \frac{1}{2}(\log 2 - \log 1) \\
> &= \frac{\log 2}{2}
> \end{aligned}$$
>
> *Remark:* [The substitution rule](#thm-substitution-rule) does not need a one-to-one transformation. [Example 3](#exm-substitution-falls-and-rises) uses one that falls and then rises.

> **NOTE:**
>
> **Exercise 2 (Substitution with a polynomial power)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.37.
>
> Evaluate the integral:
>
> $$\int_0^3 (x^3 + 3x)^8 (x^2 + 1)\,dx$$

> **NOTE:**
>
> *Solution 2*. Let $u = x^3 + 3x$. Then:
>
> $$\begin{aligned}
> du
> &= (3x^2 + 3)\,dx \\
> &= 3(x^2 + 1)\,dx \\
> \implies (x^2 + 1)\,dx
> &= \frac{du}{3}
> \end{aligned}$$
>
> Limits:
>
> - When $x = 0$: $u = 0$.
>
> - When $x = 3$:
>
>   $$\begin{aligned}
>   u &= 3^3 + 3(3) \\
>   &= 27 + 9 \\
>   &= 36.
>   \end{aligned}$$
>
> Substitute:
>
> $$\begin{aligned}
> \int_0^3 (x^3 + 3x)^8 (x^2 + 1)\,dx
> &= \frac{1}{3}\int_0^{36} u^8\,du \\
> &= \frac{1}{3}\mathopen{}\left[\frac{u^9}{9}\right]\mathclose{}_0^{36} \\
> &= \frac{36^9}{27}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 3 (Substitution with a trigonometric integrand)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.38.
>
> Evaluate the integral:
>
> $$\int_0^2 x\cos(3x^2)\,dx$$

> **NOTE:**
>
> *Solution 3*. Let $u = 3x^2$. Then $du = 6x\,dx$, meaning $x\,dx = \frac{du}{6}$.
>
> Limits:
>
> - When $x = 0$: $u = 0$.
>
> - When $x = 2$:
>
>   $$\begin{aligned}
>   u &= 3(2^2) \\
>   &= 12.
>   \end{aligned}$$
>
> Substitute:
>
> $$\begin{aligned}
> \int_0^2 x\cos(3x^2)\,dx
> &= \frac{1}{6}\int_0^{12} \cos u\,du \\
> &= \frac{1}{6}\mathopen{}\left[\sin u\right]\mathclose{}_0^{12} \\
> &= \frac{\sin 12}{6}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 4 (Improper Gaussian-kernel integral)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.39.
>
> Evaluate the improper integral:
>
> $$\int_0^\infty x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{4}\right\}\mathclose{}}\,dx$$

> **NOTE:**
>
> *Solution 4*. Let $u = x^2/4$. Then $du = \frac{x}{2}\,dx$, so $x\,dx = 2\,du$.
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

# 3 Parts rule

> **NOTE:**
>
> **Theorem 2 (Integration by parts: an integral moves the derivative from one factor to the other)** Let $u$ and $v$ be two [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) whose [derivatives](calculus-derivatives.llms.md#def-derivative) $u'$ and $v'$ are [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $u v'$ is the net [change](algebra-basics.llms.md#def-signed-difference) in $u v$ minus the integral of $u' v$ [\[2, Theorem 8.1\]](#ref-larsonCalc11e), [\[5\]](#ref-wikipedia_integration_by_parts):
>
> $$\int_a^b u(x)\, v'(x) \, dx = \mathopen{}\left[u(x)\, v(x)\right]\mathclose{}_a^b - \int_a^b u'(x)\, v(x) \, dx
> \tag{8}$$

> **NOTE:**
>
> *Proof*. By the [product rule](calculus-derivatives.llms.md#thm-product-rule), the [derivative](calculus-derivatives.llms.md#def-derivative) of $u v$ is $u v' + u' v$. So [its integral is the net change in](calculus-ftc.llms.md#cor-ftc-integral-of-deriv) $u v$:
>
> $$\int_a^b \mathopen{}\left(u(x)\, v'(x) + u'(x)\, v(x)\right)\mathclose{} \, dx = \mathopen{}\left[u(x)\, v(x)\right]\mathclose{}_a^b
> \tag{9}$$
>
> [The integral of a sum is the sum of the integrals](calculus-integration.llms.md#thm-integral-rules). Subtract the second one from both sides.

> **NOTE:**
>
> **Example 4 (The integral of the natural logarithm)** The [natural logarithm](algebra-exponentials.llms.md#def-natural-log) has no [antiderivative](calculus-integration.llms.md#def-antiderivative) in [the table of rules](calculus-integration.llms.md#thm-integral-rules). Its [derivative](calculus-derivatives.llms.md#def-derivative) $\frac{1}{x}$ is simpler. So [integrate by parts](#thm-integration-by-parts) with $u(x) = {\operatorname{log}\mathopen{}\left\{x\right\}\mathclose{}}$ and $v(x) = x$:
>
> $$\begin{aligned}
> \int_1^2 {\operatorname{log}\mathopen{}\left\{x\right\}\mathclose{}} \, dx
> &= \mathopen{}\left[x {\operatorname{log}\mathopen{}\left\{x\right\}\mathclose{}}\right]\mathclose{}_1^2 - \int_1^2 \frac{1}{x} \cdot x \, dx
> \\
> &= 2 {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}} - 1
> \end{aligned}
> \tag{10}$$
>
> [Figure 2](#fig-integration-by-parts) draws the three numbers as areas. The rectangle is $2$ wide and ${\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}$ high. The curve splits it in two. The part below the curve is the region under the [natural logarithm](algebra-exponentials.llms.md#def-natural-log), with area $2 {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}} - 1$. The part beside the curve is the rest of the rectangle. Its area is $1$, which is also the value of the last [integral](calculus-integration.llms.md#def-riemann-integral).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > region_names <- c("below the curve", "beside the curve")
> > region_colors <- c("gray85", "gray55")
> > x_grid <- seq(
> >   0.01,
> >   2,
> >   by = 0.01
> > )
> > region_rows <- tibble::tibble(region = region_names)
> > tibble::tibble(x = x_grid) |>
> >   dplyr::cross_join(region_rows) |>
> >   dplyr::mutate(
> >     log_x = log(x),
> >     curve = pmax(log_x, 0),
> >     bottom = dplyr::if_else(
> >       region == "below the curve",
> >       0,
> >       curve
> >     ),
> >     top = dplyr::if_else(
> >       region == "below the curve",
> >       curve,
> >       log(2)
> >     )
> >   ) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     curve = "Natural logarithm of x",
> >     region = "Region"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = curve
> >   ) +
> >   ggplot2::geom_ribbon(
> >     ggplot2::aes(
> >       ymin = bottom,
> >       ymax = top,
> >       fill = region
> >     )
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::scale_fill_manual(values = region_colors) +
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
> > x_grid = [step / 100 for step in range(1, 201)]
> > log_values = [math.log(x) for x in x_grid]
> > curve = [max(log_value, 0) for log_value in log_values]
> > top = math.log(2)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.fill_between(x_grid, curve, color="gainsboro", label="below the curve")
> > ax.fill_between(x_grid, curve, top, color="gray", label="beside the curve")
> > ax.plot(x_grid, curve, color="black")
> > ax.set_xlabel("Value of x")
> > ax.set_ylabel("Natural logarithm of x")
> > fig.legend(loc="outside lower center", ncols=2)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![A rectangle 2 wide and about 0.69 high. The curve of the natural logarithm runs from x = 1 on its bottom edge to its top right corner. The region below the curve is light, and the larger region to the left of the curve is dark.](calculus-substitution-parts_files/figure-html/integration-by-parts-r-3.png)](calculus-substitution-parts_files/figure-html/integration-by-parts-r-3.png "Figure 2: The rectangle with corners (0, 0) and (2, {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}), split by the graph of the natural logarithm for x from 1 to 2.")
> >
> > ## Python
> >
> > [![A rectangle 2 wide and about 0.69 high. The curve of the natural logarithm runs from x = 1 on its bottom edge to its top right corner. The region below the curve is light, and the larger region to the left of the curve is dark.](calculus-substitution-parts_files/figure-html/integration-by-parts-python-1.png)](calculus-substitution-parts_files/figure-html/integration-by-parts-python-1.png "Figure 2: The rectangle with corners (0, 0) and (2, {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}), split by the graph of the natural logarithm for x from 1 to 2.")
> >
> > Figure 2: The rectangle with corners $(0, 0)$ and $(2, {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}})$, split by the [graph](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) of the [natural logarithm](algebra-exponentials.llms.md#def-natural-log) for $x$ from $1$ to $2$.

> **NOTE:**
>
> **Exercise 5 (Integration by parts with an exponential factor)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.40.
>
> Evaluate the integral:
>
> $$\int_a^b x^3 {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\,dx$$

> **NOTE:**
>
> *Solution 5*. Factor the integrand as $x^2 \cdot\mathopen{}\left(x {\operatorname{exp}\mathopen{}\left\{-x^2/2\right\}\mathclose{}}\right)\mathclose{}$. Set:
>
> $$u = x^2, \qquad dv = x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\,dx$$
>
> Then $du = 2x\,dx$ and $v = -{\operatorname{exp}\mathopen{}\left\{-x^2/2\right\}\mathclose{}}$.
>
> Using [integration by parts](#thm-integration-by-parts) ($\int u\,dv = uv - \int v\,du$):
>
> $$\begin{aligned}
> \int_a^b x^3 {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\,dx &= \mathopen{}\left[-x^2 {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\right]\mathclose{}_a^b - \int_a^b \mathopen{}\left[-{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\right]\mathclose{}(2x\,dx)
> \\
> &= \mathopen{}\left[-x^2 {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\right]\mathclose{}_a^b + 2\int_a^b x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\,dx
> \\
> &= \mathopen{}\left[-x^2 {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\right]\mathclose{}_a^b + 2\mathopen{}\left[-{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\right]\mathclose{}_a^b
> \\
> &= \mathopen{}\left[-(x^2 + 2){\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\right]\mathclose{}_a^b
> \\
> &= (a^2 + 2){\operatorname{exp}\mathopen{}\left\{-\frac{a^2}{2}\right\}\mathclose{}} - (b^2 + 2){\operatorname{exp}\mathopen{}\left\{-\frac{b^2}{2}\right\}\mathclose{}}
> \end{aligned}$$

# Definitions on this page

- [Definition 1 (Reversed limits of integration)](#def-reversed-limits)

Back to top

## References

\[1\]

Wikipedia contributors, “Integral — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Integral>

\[2\]

R. Larson and B. H. Edwards, *Calculus*, 11th ed. Boston, MA: Cengage Learning, 2018. Available: <https://www.cengage.com/c/calculus-11e-larson/>

\[3\]

Wikipedia contributors, “Integration by substitution — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Integration_by_substitution>

\[4\]

S. J. Miller, *The probability lifesaver: Calculus review problems*. 2016. Available: <https://web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/index.htm#:~:text=http%3A//web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/supplementalchap_calcreview.pdf>

\[5\]

Wikipedia contributors, “Integration by parts — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Integration_by_parts>
