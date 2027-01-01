# Antiderivatives and Integrability

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-01 11:42:50 (PST)

# 1 Integration

Integration is the [inverse](https://morrison-lab.github.io/mcs/functions.html#def-inverse-function) operation of differentiation: it recovers a function from its [derivative](calculus-derivatives.llms.md#def-derivative) and accumulates quantities such as areas, totals, and [probabilities](https://morrison-lab.github.io/pds/probability-basics.html#def-probability). We begin with [antiderivatives](#def-antiderivative), then state basic integration rules. The [Fundamental Theorem of Calculus](calculus-ftc.llms.md#thm-ftc), with an example from probability, builds on these antiderivatives.

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist introduces integral calculus:
>
> - [Intro to Integral Calculus](https://www.youtube.com/watch?v=PNdKPsiaPhU&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [What Integral Calculus Is](https://www.youtube.com/watch?v=O7TuAb_jHTs&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

# 2 Antiderivatives

> **NOTE:**
>
> **Definition 1 (Antiderivative)** A function $F$ is an **antiderivative** of $f$ on an interval $I$ [\[1\]](#ref-wikipedia_antiderivative) if:
>
> $$\frac{\partial}{\partial x} F(x) = f(x), \quad \forall x \in I$$
>
> Finding an antiderivative of $f$ is called **antidifferentiation**, or **antidifferentiating** $f$.
>
> [\[2, Sec. 4.1, pp. 248–249\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Definition 2 (Indefinite integral)** The **indefinite integral** of $f$ [\[1\]](#ref-wikipedia_antiderivative) is the family of all antiderivatives ([Definition 1](#def-antiderivative)) of $f$:
>
> $$\int f(x)\,dx = F(x) + C$$
>
> where $F$ is any one antiderivative of $f$ and $C$ is an arbitrary constant of integration.
>
> [\[2, Sec. 4.1, pp. 248–249\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 1 (Antiderivative of** $x^2$) For $f(x) = x^2$, an antiderivative is $F(x) = \frac{x^3}{3}$, since
>
> $$\begin{aligned}
> \frac{\partial}{\partial x}\frac{x^3}{3} &= x^2 \\
> &= f(x).
> \end{aligned}$$
>
> Adding any constant $C$ gives another antiderivative; for example, with $C = 7$, $F(x) = \frac{x^3}{3} + 7$ also satisfies $F'(x) = x^2$, since adding a constant does not change the derivative. $G(x) = x^3$ is not an antiderivative of $x^2$: $G'(x) = 3x^2 \ne x^2$ for $x \ne 0$.
>
> See [Figure 1](#fig-antiderivatives).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > ggplot2::ggplot() +
> >   ggplot2::geom_function(fun = \(x) x^2, xlim = x_lim, linewidth = 1) +
> >   ggplot2::labs(x = "Input, x", y = expression("Integrand, " * f(x))) +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![](calculus-integration_files/figure-html/antiderivatives-f-code-1.png)](calculus-integration_files/figure-html/antiderivatives-f-code-1.png "Figure 1 (a): The function f(x) = x^2.")
> >
> > \(a\) The function $f(x) = x^2$.
> >
> > Show code
> >
> > ``` downlit
> > x_seq <- seq(x_lim[1], x_lim[2], length.out = 200)
> > df <- C_vals |>
> >   lapply(\(C) {
> >     tibble::tibble(
> >       x = x_seq,
> >       y = x_seq^3 / 3 + C,
> >       C = factor(C)
> >     )
> >   }) |>
> >   dplyr::bind_rows()
> >
> > ggplot2::ggplot(df, ggplot2::aes(x = x, y = y, color = C)) +
> >   ggplot2::geom_line(linewidth = 0.8) +
> >   ggplot2::labs(
> >     x = "Input, x",
> >     y = expression("Antiderivative, " * F(x)),
> >     color = "C"
> >   ) +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![](calculus-integration_files/figure-html/antiderivatives-F-code-1.png)](calculus-integration_files/figure-html/antiderivatives-F-code-1.png "Figure 1 (b): Family of antiderivatives F(x) = x^3/3 + C.")
> >
> > \(b\) Family of antiderivatives $F(x) = x^3/3 + C$.
> >
> > Figure 1: The function $f(x) = x^2$ and five antiderivatives $F(x) = x^3/3 + C$ for $C \in \{-2, -1, 0, 1, 2\}$. Each antiderivative has the same derivative $f$; they differ only by a vertical shift.

> **NOTE:**
>
> **Theorem 1 (Basic integration rules)** Each antiderivative in the table is defined only up to an arbitrary constant $C$ (see [Definition 1](#def-antiderivative)); the table omits $+ C$ from every row for brevity.
>
> | Function $f(x)$ | Antiderivative $F(x)$ | Condition |
> |:--:|:--:|:---|
> | $c$ | $cx$ | — |
> | $x^n$ | $\dfrac{x^{n+1}}{n+1}$ | $n \ne -1$ |
> | $\dfrac{1}{x}$ | ${\operatorname{log}\mathopen{}\left\{\mathopen{}\left|x\right|\mathclose{}\right\}\mathclose{}}$ | $x \ne 0$ |
> | $\text{e}^{x}$ | $\text{e}^{x}$ | (self-antiderivative) |
> | $\text{e}^{cx}$ | $\dfrac{1}{c}\text{e}^{cx}$ | $c \ne 0$ |
> | $\sin x$ | $-\cos x$ | — |
> | $\cos x$ | $\sin x$ | — |
> | $c \cdot f(x)$ | $c \cdot F(x)$ | — |
> | $f(x) + g(x)$ | $F(x) + G(x)$ | — |
>
> The first two rows, the trigonometric rows ($\sin x$, $\cos x$), and the bottom two rows (linearity) are from [\[2, Sec. 4.1, p. 250 “Basic Integration Rules”\]](#ref-larsonCalc11e); $1/x$ is from [\[2, Sec. 5.2, Theorem 5.5, p. 324\]](#ref-larsonCalc11e); $\text{e}^{x}$ and $\text{e}^{cx}$ are from [\[2, Sec. 5.4, Theorem 5.12, p. 346\]](#ref-larsonCalc11e).

> **NOTE:**
>
> **Example 2 (Antiderivative of** $3x^2 - 1$) By the power rule ($n = 2$) and linearity from [Theorem 1](#thm-integral-rules):
>
> $$\begin{aligned}
> \int \mathopen{}\left(3x^2 - 1\right)\mathclose{}\,dx
> &= 3 \cdot\frac{x^3}{3} - x + C \\
> &= x^3 - x + C.
> \end{aligned}$$
>
> Verify by differentiating:
>
> $$\begin{aligned}
> \frac{\partial}{\partial x}\mathopen{}\left(x^3 - x + C\right)\mathclose{} &= 3x^2 - 1 \\
> &= f(x),
> \end{aligned}$$
>
> as required.

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has videos on these rules:
>
> - [The Integral Calculus Rules](https://www.youtube.com/watch?v=d-pyobAQ0iI&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Indefinite Integral Exercises](https://www.youtube.com/watch?v=PoTWa8X_EpI&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

# 3 Regularity conditions

> **NOTE:**
>
> **Definition 3 (Differentiable on an interval)** A function $f$ is **differentiable on** an interval if it is differentiable ([Definition 8 in Derivatives](calculus-derivatives.llms.md#def-differentiable)) at every point of the interval other than its [endpoints](https://morrison-lab.github.io/mcs/sets.html#def-interval), and, at each endpoint that belongs to the interval, it has the one-sided derivative ([Definition 14 in Derivatives](calculus-derivatives.llms.md#def-one-sided-derivative)) from inside the interval: the right-hand derivative at the left endpoint and the left-hand derivative at the right endpoint.
>
> [\[2, Sec. 2.1, p. 100\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 3 (Differentiable on one interval but not another)**
>
> - $f(x) = x^2$ is [differentiable on](#def-differentiable-on) $[0, 1]$: the computation of [Example 7 in Derivatives](calculus-derivatives.llms.md#exm-differentiable), with $3$ replaced by any $c$, gives ${\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}} = 2c + h$. Its [limit](calculus-derivatives.llms.md#def-limit) as $h \to 0$ is $2c$, including the one-sided limits at the endpoints $0$ and $1$.
> - $g(x) = \sqrt[3]{x}$ is differentiable on $[1, 2]$ but not on $[-1, 1]$. The input $0$ is in $[-1, 1]$ and is not an endpoint, and [Example 7 in Derivatives](calculus-derivatives.llms.md#exm-differentiable) shows that $g$ is not [differentiable](calculus-derivatives.llms.md#def-differentiable) there. In [Figure 2](#fig-cube-root), the curve is vertical at $0$.
>
> Show code
>
> ``` downlit
> cube_root_outputs <- seq(-1, 1.26, by = 0.01)
> cube_root_curve <- tibble::tibble(y = cube_root_outputs) |>
>   dplyr::mutate(x = y^3) |>
>   labelled::set_variable_labels(x = "input, x", y = "output, g(x)")
> cube_root_smooth <- cube_root_curve |>
>   dplyr::filter(x >= 1)
> cube_root_origin <- tibble::tibble(x = 0, y = 0)
>
> cube_root_curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = y) +
>   ggplot2::geom_path() +
>   ggplot2::geom_path(data = cube_root_smooth, linewidth = 2) +
>   ggplot2::geom_point(data = cube_root_origin, size = 3)
> ```
>
> > **NOTE:**
> >
> > [![An S-shaped curve through (-1, -1), (0, 0), and (1, 1). It flattens away from 0 on both sides, and it runs straight up through the dot at (0, 0). The part from x = 1 to x = 2 is thicker and nearly straight.](calculus-integration_files/figure-html/fig-cube-root-1.png)](calculus-integration_files/figure-html/fig-cube-root-1.png "Figure 2: The cube root function. The curve is vertical at the dot, where the input is 0, so the function has no derivative there. Between the inputs 1 and 2, drawn thicker, it has one everywhere.")
> >
> > Figure 2: The cube root function. The curve is vertical at the dot, where the input is 0, so the function has no derivative there. Between the inputs 1 and 2, drawn thicker, it has one everywhere.

> **NOTE:**
>
> **Definition 4 (Continuous function)** A function $f$ is **continuous at** $x = c$ [\[3\]](#ref-wikipedia_continuous_function) if all three conditions hold:
>
> 1.  $f(c)$ is defined,
> 2.  $\lim_{x \to c} f(x)$ exists, and
> 3.  $\lim_{x \to c} f(x) = f(c)$.
>
> [\[2, Sec. 1.4, p. 73\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Definition 5 (Discontinuous function)** If any of the three conditions of [Definition 4](#def-continuous) fails, $f$ is **discontinuous** at $c$.
>
> [\[2, Sec. 1.4, p. 73\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 4 (A continuous function, and one failure of each condition)**
>
> - $f(x) = x^2$ is continuous at $c = 1$: $f(1) = 1$ is defined, and
>
>   $$\begin{aligned}
>   \lim_{x \to 1} x^2 &= 1 \\
>   &= f(1).
>   \end{aligned}$$
>
> - $g(x) = \tfrac{x^2 - 1}{x - 1}$ fails condition 1 at $c = 1$: $g(1)$ is not defined (it would divide by zero), even though
>
>   $$\begin{aligned}
>   \lim_{x \to 1} g(x) &= \lim_{x \to 1} (x + 1) \\
>   &= 2
>   \end{aligned}$$
>
>   exists ($x^2 - 1 = (x - 1)(x + 1)$, and the factor $x - 1$ cancels for $x \ne 1$).
>
> - The step function $H(x) = 1$ for $x \ge 0$ and $H(x) = 0$ for $x < 0$ fails condition 2 at $c = 0$: values to the left are all $0$ and values to the right are all $1$, so $\lim_{x \to 0} H(x)$ does not exist.
>
> - $k(x) = x^2$ for $x \ne 1$, with $k(1) = 5$, fails condition 3 at $c = 1$: $\lim_{x \to 1} k(x) = 1$ exists but differs from $k(1) = 5$.

> **NOTE:**
>
> **Definition 6 (Jump discontinuity)** A function $f$ has a **jump discontinuity** at $c$ [\[4\]](#ref-wikipedia_classification_of_discontinuities) if both one-sided limits ([Definition 4 in Derivatives](calculus-derivatives.llms.md#def-one-sided-limit)) $\lim_{x \to c^-} f(x)$ and $\lim_{x \to c^+} f(x)$ exist but are not equal. Then $\lim_{x \to c} f(x)$ does not exist, so $f$ is discontinuous at $c$ ([Definition 5](#def-discontinuous)).

> **NOTE:**
>
> **Example 5 (A jump discontinuity, and a discontinuity that is not a jump)**
>
> - The step function $H$ of [Example 2 in Derivatives](calculus-derivatives.llms.md#exm-one-sided-limit) has a jump discontinuity at $0$: $\lim_{x \to 0^-} H(x) = 0$ and $\lim_{x \to 0^+} H(x) = 1$ both exist, and $0 \ne 1$. The size of the jump is $1 - 0 = 1$.
> - $g(x) = \tfrac{x^2 - 1}{x - 1}$ of [Example 4](#exm-continuous) is discontinuous at $1$, because $g(1)$ is not defined, but it does not have a jump discontinuity there: for $x \ne 1$, $g(x) = x + 1$, so both one-sided limits at $1$ equal $1 + 1 = 2$.

> **NOTE:**
>
> **Definition 7 (Continuous on a closed interval)** A function $f$ is **continuous on** a closed interval $[a, b]$ if all three conditions hold:
>
> 1.  $f$ is continuous ([Definition 4](#def-continuous)) at every point of the open interval $(a, b)$,
> 2.  $\lim_{x \to a^+} f(x) = f(a)$, and
> 3.  $\lim_{x \to b^-} f(x) = f(b)$.
>
> [\[2, Sec. 1.4, p. 73\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 6 (Continuity on** $\lbrack 0, 1\rbrack$ uses one-sided limits at the endpoints) Let $f(x) = \sqrt{x}$, the [square root](algebra-basics.llms.md#def-square-root), defined for $x \ge 0$. Because $f$ is undefined for $x < 0$, only the right-hand limit of $f$ at $0$ makes sense, and [Definition 7](#def-continuous-on-interval) asks only for that [one-sided limit](calculus-derivatives.llms.md#def-one-sided-limit) at the endpoint $0$. Here $f$ is continuous at every point of $(0, 1)$,
>
> $$\begin{aligned}
> \lim_{x \to 0^+} \sqrt{x} &= 0 \\
> &= f(0),
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> \lim_{x \to 1^-} \sqrt{x} &= 1 \\
> &= f(1),
> \end{aligned}$$
>
> so $f$ is [continuous on](#def-continuous-on-interval) $[0, 1]$. [Figure 3](#fig-continuous-on-sqrt) shows its [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph), which has no break anywhere on $[0, 1]$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_values <- seq(0, 1, length.out = 401)
> > root_values <- sqrt(x_values)
> > curve <- tibble::tibble(x = x_values, y = root_values)
> > endpoints <- tibble::tribble(
> >   ~x, ~y,
> >   0, 0,
> >   1, 1
> > )
> >
> > curve |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x, y = y) +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_point(data = endpoints, size = 2.5)
> > ```
> >
> > [![The graph of the square root of x for x from 0 to 1: an unbroken curve rising steeply from the point (0, 0) and flattening as it reaches the point (1, 1). Both endpoints are marked with filled dots.](calculus-integration_files/figure-html/continuous-on-sqrt-plot-1.png)](calculus-integration_files/figure-html/continuous-on-sqrt-plot-1.png "Figure 3: The square root f(x) = \sqrt{x} on [0, 1]. The curve meets both filled endpoints, (0, 0) and (1, 1), without a jump.")
> >
> > Figure 3: The [square root](algebra-basics.llms.md#def-square-root) $f(x) = \sqrt{x}$ on $[0, 1]$. The curve meets both filled [endpoints](https://morrison-lab.github.io/mcs/sets.html#def-interval), $(0, 0)$ and $(1, 1)$, without a jump.

> **NOTE:**
>
> **Example 7 (A function not continuous on** $\lbrack 0, 1\rbrack$) Let $f(x) = 0$ for $0 \le x < 1$ and $f(1) = 2$. Conditions 1 and 2 of [Definition 7](#def-continuous-on-interval) hold, but
>
> $$\begin{aligned}
> \lim_{x \to 1^-} f(x) &= 0 \\
> &\ne 2 \\
> &= f(1),
> \end{aligned}$$
>
> so condition 3 fails and $f$ is not continuous on $[0, 1]$. [Figure 4](#fig-not-continuous-on) shows the jump at $x = 1$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > segment <- tibble::tribble(
> >   ~x, ~y,
> >   0, 0,
> >   1, 0
> > )
> > open_end <- tibble::tibble(x = 1, y = 0)
> > value_at_one <- tibble::tibble(x = 1, y = 2)
> >
> > segment |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x, y = y) +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_point(data = open_end, shape = 21, fill = "white", size = 2.5) +
> >   ggplot2::geom_point(data = value_at_one, size = 2.5)
> > ```
> >
> > [![A horizontal segment at height 0 from x = 0 to x = 1, ending in an open circle at (1, 0), and a separate filled dot at (1, 2) above it.](calculus-integration_files/figure-html/not-continuous-on-plot-1.png)](calculus-integration_files/figure-html/not-continuous-on-plot-1.png "Figure 4: The function with f(x) = 0 for 0 \le x < 1 and f(1) = 2. The open circle at (1, 0) marks the left-hand limit of f at 1,  and the filled dot at (1, 2) is f(1).")
> >
> > Figure 4: The function with $f(x) = 0$ for $0 \le x < 1$ and $f(1) = 2$. The open circle at $(1, 0)$ marks the [left-hand limit](calculus-derivatives.llms.md#def-one-sided-limit) of $f$ at $1$, and the filled dot at $(1, 2)$ is $f(1)$.

> **NOTE:**
>
> **Definition 8**
>
> #### Partition of an interval
>
> A **partition** $\mathcal{P}$ of a closed interval $[a, b]$ [\[5\]](#ref-wikipedia_partition_of_an_interval) is a finite list of points
>
> $$\begin{aligned}
> a
> &= x_0 \\
> &< x_1 \\
> &< \cdots \\
> &< x_n \\
> &= b.
> \end{aligned}$$
>
> It splits $[a, b]$ into the $n$ subintervals $[x_{i-1}, x_i]$, of widths $\Delta x_i \stackrel{\text{def}}{=}x_i - x_{i-1}$.
>
> [\[2, Sec. 4.3\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 8 (A partition of** $\lbrack 0, 1\rbrack$) The points $0 < 0.25 < 0.5 < 1$ form a partition of $[0, 1]$ with $n = 3$ subintervals, of widths $\Delta x_1 = 0.25$, $\Delta x_2 = 0.25$, and $\Delta x_3 = 0.5$.

> **NOTE:**
>
> **Example 9 (Lists that are not partitions of** $\lbrack 0, 1\rbrack$)
>
> - $0, 0.5, 0.25, 1$ is not a partition: the points are not increasing, since $0.5 > 0.25$.
> - $0 < 0.5$ is not a partition of $[0, 1]$: its last point is $0.5$, not $b = 1$.

> **NOTE:**
>
> **Definition 9 (Mesh of a partition)** The **mesh** of a partition $\mathcal{P}$ ([Definition 8](#def-partition)) is its largest subinterval width,
>
> $$\mathopen{}\left\lVert\mathcal{P}\right\rVert\mathclose{} \stackrel{\text{def}}{=}\max_{i \in \mathopen{}\left\{1, \ldots, n\right\}\mathclose{}} \Delta x_i,$$
>
> where $n$ is the number of subintervals of $\mathcal{P}$.
>
> [\[2, Sec. 4.3\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 10 (The mesh of a partition of** $\lbrack 0, 1\rbrack$) For the partition of $[0, 1]$ in [Example 8](#exm-partition), with widths $\Delta x_1 = 0.25$, $\Delta x_2 = 0.25$, and $\Delta x_3 = 0.5$, the mesh is the largest of these widths, $\mathopen{}\left\lVert\mathcal{P}\right\rVert\mathclose{} = 0.5$.

> **NOTE:**
>
> **Definition 10 (Sample point)** For a partition $\mathcal{P}$ of $[a, b]$ ([Definition 8](#def-partition)), choose a **sample point** $x_i^*$ in each subinterval $[x_{i-1}, x_i]$.
>
> [\[2, Sec. 4.3\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Definition 11 (Riemann sum)** Let $f$ be a function on $[a, b]$, let $\mathcal{P}$ be a partition
>
> $$\begin{aligned}
> a &= x_0 \\
> &< x_1 \\
> &< \cdots \\
> &< x_n \\
> &= b
> \end{aligned}$$
>
> of $[a, b]$ ([Definition 8](#def-partition)), and choose a sample point $x_i^*$ ([Definition 10](#def-sample-point)) in each subinterval $[x_{i-1}, x_i]$. The **Riemann sum** of $f$ for $\mathcal{P}$ [\[6\]](#ref-wikipedia_riemann_sum) and these sample points is
>
> $$\sum_{i=1}^nf(x_i^*)\,\Delta x_i,$$
>
> where $\Delta x_i = x_i - x_{i-1}$.
>
> [\[2, Sec. 4.3\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 11 (A Riemann sum for** $x^2$ on $\lbrack 0, 1\rbrack$) Let $f(x) = x^2$, take the partition $0 < 0.25 < 0.5 < 1$ of [Example 8](#exm-partition), with widths $\Delta x_1 = 0.25$, $\Delta x_2 = 0.25$, and $\Delta x_3 = 0.5$, and take each sample point at the right end of its subinterval: $x_1^* = 0.25$, $x_2^* = 0.5$, and $x_3^* = 1$. Then
>
> $$\begin{aligned}
> \sum_{i=1}^{3} f(x_i^*)\,\Delta x_i
> &= f(0.25) \cdot 0.25 + f(0.5) \cdot 0.25 + f(1) \cdot 0.5
> && \text{(write out the three terms)}
> \\
> &= 0.0625 \cdot 0.25 + 0.25 \cdot 0.25 + 1 \cdot 0.5
> && \text{(evaluate } f(x) = x^2 \text{)}
> \\
> &= 0.015625 + 0.0625 + 0.5
> && \text{(multiply)}
> \\
> &= 0.578125
> && \text{(add)}
> \end{aligned}$$

> **NOTE:**
>
> **Definition 12 (Riemann integral (definite integral))**
>
> Let $f$ be a [bounded](algebra-convexity.llms.md#def-bounded) function on $[a, b]$. For each partition $\mathcal{P}$ of $[a, b]$ ([Definition 8](#def-partition)), choose a sample point $x_i^*$ in each subinterval $[x_{i-1}, x_i]$. The **Riemann integral** of $f$ over $[a, b]$ [\[7\]](#ref-wikipedia_riemann_integral) (also called the **definite integral** of $f$ from $a$ to $b$) is the limit of the Riemann sums ([Definition 11](#def-riemann-sum)) as the mesh ([Definition 9](#def-mesh)) shrinks to zero:
>
> $$\int_a^b f(x)\,dx \stackrel{\text{def}}{=}\lim_{\mathopen{}\left\lVert\mathcal{P}\right\rVert\mathclose{} \to 0} \sum_{i=1}^nf(x_i^*)\,\Delta x_i,$$
>
> when that limit exists and has the same value for every choice of the partitions and of the sample points $x_i^*$.
>
> [\[2, Sec. 4.3, p. 272\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 12 (Two Riemann sums for a drug’s concentration in the blood)** The [`Theoph`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/Theoph.html) data in R come from a study of the asthma drug theophylline. One person took a dose and then gave 11 blood samples in about a day. Let $f(x)$ be the concentration of the drug in the blood, in milligrams per liter, $x$ hours after the dose. The [definite integral](#def-riemann-integral) of $f$ is the area under the concentration curve.
>
> The hours of the samples, $x_0$ to $x_{10}$, form a [partition](#def-partition) of $[0, 24.37]$ into 10 subintervals. The value of $f$ is known only at those hours, so each [sample point](#def-sample-point) is an end of its subinterval. The left ends and the right ends give two [Riemann sums](#def-riemann-sum):
>
> $$\begin{aligned}
> \sum_{i=1}^{10} f(x_{i-1})\,\Delta x_i &\approx 167.7
> \\
> \sum_{i=1}^{10} f(x_i)\,\Delta x_i &\approx 130.2
> \end{aligned}
> \tag{1}$$
>
> Their unit is milligrams per liter times hours. [Figure 5](#fig-riemann-sum-theophylline) draws each [sum](algebra-sums.llms.md#def-summation) as the total area of its rectangles.
>
> The two sums differ by about 37.5, and the last subinterval accounts for about 32.6 of that difference. It is 12.25 hours wide, which is the [mesh](#def-mesh) of the partition. If the concentration kept falling in those hours, more samples there would bring the two sums closer together.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > end_names <- c("left ends", "right ends")
> > left_hours <- head(sample_hours, -1)
> > right_hours <- tail(sample_hours, -1)
> > all_starts <- c(left_hours, left_hours)
> > all_ends <- c(right_hours, right_hours)
> > heights <- c(left_conc, right_conc)
> > panels <- rep(end_names, each = part_count)
> > rectangles <- tibble::tibble(
> >   start = all_starts,
> >   end = all_ends,
> >   height = heights,
> >   sample_point = panels
> > )
> > hours_label <- "Hours after the dose"
> > concentration_label <- "Concentration (mg/L)"
> >
> > rectangles |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     xmin = start,
> >     xmax = end,
> >     ymin = 0,
> >     ymax = height
> >   ) +
> >   ggplot2::geom_rect(
> >     fill = "grey80",
> >     colour = "grey40"
> >   ) +
> >   ggplot2::geom_point(
> >     data = one_person,
> >     mapping = ggplot2::aes(
> >       x = Time,
> >       y = conc
> >     ),
> >     inherit.aes = FALSE,
> >     colour = "firebrick"
> >   ) +
> >   ggplot2::facet_wrap("sample_point") +
> >   ggplot2::xlab(hours_label) +
> >   ggplot2::ylab(concentration_label)
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > # the first person in R's Theoph data
> > hours = [
> >     0, 0.25, 0.57, 1.12, 2.02, 3.82, 5.1, 7.03, 9.05, 12.12, 24.37,
> > ]
> > concentration = [
> >     0.74, 2.84, 6.57, 10.5, 9.66, 8.58, 8.36, 7.47, 6.89, 5.94, 3.28,
> > ]
> > starts, ends = hours[:-1], hours[1:]
> > widths = [end - start for start, end in zip(starts, ends, strict=True)]
> >
> > fig, (left, right) = plt.subplots(
> >     1, 2, figsize=(7, 3.6), sharey=True, layout="constrained"
> > )
> > left_bars = left.bar(
> >     starts, concentration[:-1], width=widths, align="edge",
> >     color="0.8", edgecolor="0.4",
> > )
> > right_bars = right.bar(
> >     starts, concentration[1:], width=widths, align="edge",
> >     color="0.8", edgecolor="0.4",
> > )
> > left_points = left.scatter(
> >     hours, concentration, color="firebrick", zorder=3
> > )
> > right_points = right.scatter(
> >     hours, concentration, color="firebrick", zorder=3
> > )
> > left_title = left.set_title("left ends")
> > right_title = right.set_title("right ends")
> > time_label = fig.supxlabel("Hours after the dose")
> > height_label = left.set_ylabel("Concentration (mg/L)")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two panels with the same 11 points. The concentration starts below 1, rises to 10.5 after about an hour, and falls to about 3.3 at the last sample. In the left panel each rectangle is as high as the point at its left end, and in the right panel as high as the point at its right end. The last rectangle covers half of the time axis and is much higher in the left panel.](calculus-integration_files/figure-html/riemann-sum-theophylline-r-1.png)](calculus-integration_files/figure-html/riemann-sum-theophylline-r-1.png "Figure 5: The 11 samples (red) and the rectangles of the two Riemann sums in Equation 1.")
> >
> > ## Python
> >
> > [![Two panels with the same 11 points. The concentration starts below 1, rises to 10.5 after about an hour, and falls to about 3.3 at the last sample. In the left panel each rectangle is as high as the point at its left end, and in the right panel as high as the point at its right end. The last rectangle covers half of the time axis and is much higher in the left panel.](calculus-integration_files/figure-html/riemann-sum-theophylline-python-1.png)](calculus-integration_files/figure-html/riemann-sum-theophylline-python-1.png "Figure 5: The 11 samples (red) and the rectangles of the two Riemann sums in Equation 1.")
> >
> > Figure 5: The 11 samples (red) and the rectangles of the two [Riemann sums](#def-riemann-sum) in [Equation 1](#eq-riemann-sum-theophylline).

> **NOTE:**
>
> **Definition 13 (Riemann integrable)** A bounded function $f$ is **Riemann integrable on** $[a, b]$ if the Riemann sums ([Definition 11](#def-riemann-sum)) $\sum_{i=1}^nf(x_i^*)\,\Delta x_i$, over partitions $\mathcal{P}$ of $[a, b]$ ([Definition 8](#def-partition)) with a sample point $x_i^*$ in each subinterval $[x_{i-1}, x_i]$, approach a real-number limit as the mesh $\mathopen{}\left\lVert\mathcal{P}\right\rVert\mathclose{}$ ([Definition 9](#def-mesh)) shrinks to zero, and that limit is the same for every choice of the partitions and of the sample points.
>
> [\[2, Sec. 4.3, p. 272\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 13 (A constant function is integrable)** Let $f(x) = 2$ on $[0, 3]$. For every partition and every choice of sample points,
>
> $$\begin{aligned}
> \sum_{i=1}^nf(x_i^*)\,\Delta x_i
> &= \sum_{i=1}^n2\,\Delta x_i
> && \text{(} f \text{ is } 2 \text{ everywhere)}
> \\
> &= 2 \sum_{i=1}^n\Delta x_i
> && \text{(factor out the constant)}
> \\
> &= 2 \cdot(3 - 0)
> && \text{(the widths add up to the length of } [0, 3] \text{)}
> \\
> &= 6,
> && \text{(multiply)}
> \end{aligned}$$
>
> so the sums have the same limit, $6$, for every choice: $f$ is Riemann integrable on $[0, 3]$ ([Definition 13](#def-integrable)), and $\int_0^3 2\,dx = 6$ ([Definition 12](#def-riemann-integral)).

> **NOTE:**
>
> **Definition 14 (Integrand)** In an integral such as $\int_a^b f(x)\,dx$ ([Definition 12](#def-riemann-integral)) or $\int f(x)\,dx$ ([Definition 2](#def-indefinite-integral)), the function $f$ being integrated is the **integrand**.

> **NOTE:**
>
> **Example 14 (Integrands)**
>
> - In $\int_0^3 2\,dx = 6$ ([Example 13](#exm-integrable-constant)), the [integrand](#def-integrand) is the [constant function](algebra-polynomials.llms.md#def-constant-function) $f(x) = 2$, and the [limits of integration](algebra-sums.llms.md#def-limits-of-integration) are $0$ and $3$.
> - In $\int \mathopen{}\left(3x^2 - 1\right)\mathclose{}\,dx = x^3 - x + C$ ([Example 2](#exm-integral-rules-quadratic)), the integrand is $f(x) = 3x^2 - 1$; its value at $x = 2$ is $3 \cdot 4 - 1 = 11$.

> **NOTE:**
>
> *Remark 1* (Riemann integrable functions and Riemann integrals). A bounded function $f$ is Riemann integrable on $[a, b]$ exactly when its Riemann integral $\int_a^b f(x)\,dx$ ([Definition 12](#def-riemann-integral)) exists; the integral is the common limit of the sums. For example, let $g(x) = 1$ when $x$ is [rational](https://morrison-lab.github.io/mcs/number-systems.html#def-rational-numbers) and $g(x) = 0$ when $x$ is [irrational](https://morrison-lab.github.io/mcs/number-systems.html#def-irrational-numbers), on $[0, 1]$. Every subinterval contains both rational and irrational points. Choosing every sample point rational gives $\sum_{i=1}^n1 \cdot\Delta x_i = 1$ for every partition, because the widths $\Delta x_i$ add up to the length $1 - 0 = 1$ of $[0, 1]$, and choosing every sample point irrational gives $\sum_{i=1}^n0 \cdot\Delta x_i = 0$. The two limits differ, so $g$ is not Riemann integrable on $[0, 1]$, and $\int_0^1 g(x)\,dx$ does not exist.

> **NOTE:**
>
> **Definition 15 (Equal-width Riemann sum)** For a bounded function $f$ on $[a, b]$ and a positive integer $n$, split $[a, b]$ into $n$ subintervals of equal width $\Delta x \stackrel{\text{def}}{=}(b - a)/n$, and let $x_i^*$ be any point in the $i$-th subinterval. The **equal-width Riemann sum** is
>
> $$S_n \stackrel{\text{def}}{=}\sum_{i=1}^nf(x_i^*)\,\Delta x.$$

> **NOTE:**
>
> **Example 15 (An equal-width Riemann sum)** Let $f(x) = x^2$ on $[0, 1]$, with $n = 2$, so $\Delta x = 1/2$, and take each sample point at the right end of its subinterval: $x_1^* = \frac{1}{2}$ and $x_2^* = 1$. Then
>
> $$\begin{aligned}
> S_2
> &= f\mathopen{}\left(\tfrac{1}{2}\right)\mathclose{} \cdot\tfrac{1}{2} + f(1) \cdot\tfrac{1}{2}
> && \text{(equal-width Riemann sum with } n = 2 \text{)}
> \\
> &= \tfrac{1}{4} \cdot\tfrac{1}{2} + 1 \cdot\tfrac{1}{2}
> && \text{(evaluate } f(x) = x^2 \text{)}
> \\
> &= \tfrac{5}{8}
> && \text{(add)}
> \end{aligned}$$

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has videos on approximating an area by a sum of simple pieces, as a Riemann sum does, and on computing such sums in Python:
>
> - [The Method of Exhaustion](https://www.youtube.com/watch?v=h0gPomI3h8o&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Numeric Integration with Python](https://www.youtube.com/watch?v=f4nfLIkNv0A&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

Before stating the Fundamental Theorem of Calculus, we record two prerequisite results. The usual statement of the Fundamental Theorem of Calculus assumes that the integrand $f$ is continuous on $[a, b]$; [continuity](#def-continuous) is [sufficient](https://morrison-lab.github.io/mcs/proof-writing.html#def-sufficient-condition) there, though not necessary. The two results are “differentiability implies continuity”, which says where continuity comes from, and “continuity implies integrability”, which says what continuity gives us.

> **NOTE:**
>
> **Theorem 2 (Differentiability implies continuity)** If $f$ is differentiable at $x = c$, then $f$ is continuous at $x = c$.
>
> [\[2, Theorem 2.1, p. 106\]](#ref-larsonCalc11e)

> **NOTE:**
>
> *Proof*.
>
> Because $f'(c)$ exists, $f(c)$ is defined, and:
>
> $$\begin{aligned}
> \lim_{h \to 0} {{\Delta_{h}} f\mathopen{}\left(c\right)\mathclose{}}
> &= \lim_{h \to 0} \mathopen{}\left({\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}} \cdot h\right)\mathclose{}
> && \text{(multiply and divide by } h \neq 0 \text{)}
> \\
> &= \mathopen{}\left(\lim_{h \to 0} {\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}}\right)\mathclose{} \cdot\mathopen{}\left(\lim_{h \to 0} h\right)\mathclose{}
> && \text{(limit of a product, both limits exist)}
> \\
> &= f'(c) \cdot 0
> && \text{(definition of } f'(c) \text{)}
> \\
> &= 0
> && \text{(multiply)}
> \end{aligned}
> \tag{2}$$
>
> So $\lim_{h \to 0} f(c + h) = f(c)$, which is $\lim_{x \to c} f(x) = f(c)$ with $x = c + h$; all three conditions of [Definition 4](#def-continuous) hold.

> **NOTE:**
>
> **Example 16 (Differentiable, hence continuous:** $x^3 - x$) $f(x) = x^3 - x$ is differentiable everywhere (with derivative $f'(x) = 3x^2 - 1$), so by [Theorem 2](#thm-diff-implies-cont) it is continuous everywhere.

> **NOTE:**
>
> **Example 17 (Continuous but not differentiable:** $\mathopen{}\left|x\right|\mathclose{}$) The absolute-value function $f(x) = \mathopen{}\left|x\right|\mathclose{}$ is continuous at $x = 0$, since
>
> $$\begin{aligned}
> \lim_{x \to 0}\mathopen{}\left|x\right|\mathclose{} &= 0 \\
> &= \mathopen{}\left|0\right|\mathclose{},
> \end{aligned}$$
>
> but it is not differentiable at $x = 0$: its left-hand derivative there is $-1$ and its right-hand derivative is $+1$ ([Example 10 in Derivatives](calculus-derivatives.llms.md#exm-one-sided-derivative)).
>
> This [counterexample](https://morrison-lab.github.io/mcs/proof-writing.html#def-counterexample) shows that the [converse](https://morrison-lab.github.io/mcs/proof-writing.html#def-converse) of [Theorem 2](#thm-diff-implies-cont) fails: continuity does not imply differentiability. See [Figure 6](#fig-abs-value).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > ggplot2::ggplot() +
> >   ggplot2::geom_function(fun = abs, xlim = c(-2, 2), linewidth = 1) +
> >   ggplot2::geom_point(ggplot2::aes(x = 0, y = 0), size = 3) +
> >   ggplot2::labs(x = "Input, x", y = expression("Output, " * f(x) == abs(x))) +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![](calculus-integration_files/figure-html/abs-value-code-1.png)](calculus-integration_files/figure-html/abs-value-code-1.png "Figure 6: f(x) = \mathopen{}\left|x\right|\mathclose{} has a sharp corner at x = 0 (not differentiable there) but is continuous everywhere: no gaps or jumps.")
> >
> > Figure 6: $f(x) = \mathopen{}\left|x\right|\mathclose{}$ has a sharp corner at $x = 0$ (not differentiable there) but is continuous everywhere: no gaps or jumps.

> **NOTE:**
>
> **Theorem 3 (Continuity implies integrability)** If $f$ is continuous on the closed interval $[a, b]$, then $f$ is integrable on $[a, b]$ (i.e., the Riemann integral $\int_a^b f(x)\,dx$ exists and is finite).
>
> [\[2, Theorem 4.4, p. 272\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 18 (Continuous, hence integrable: polynomials)** Every [polynomial](algebra-polynomials.llms.md#def-polynomial) is [continuous on](#def-continuous-on-interval) $\mathbb{R}$, so by [Theorem 3](#thm-cont-implies-int) every polynomial is integrable on every closed interval $[a, b]$.

> **NOTE:**
>
> **Example 19 (Integrable but not continuous: a step function)** Let $f(x) = 0$ for $x < \tfrac{1}{2}$ and $f(x) = 1$ for $x \ge \tfrac{1}{2}$. Then $f$ has a jump discontinuity ([Definition 6](#def-jump-discontinuity)) at $x = \tfrac{1}{2}$, but it is integrable on $[0, 1]$:
>
> $$\begin{aligned}
> \int_0^1 f(x)\,dx
> &= \int_0^{1/2} 0\,dx + \int_{1/2}^1 1\,dx \\
> &= 0 + \tfrac{1}{2} \\
> &= \tfrac{1}{2}.
> \end{aligned}$$
>
> This counterexample shows that the converse of [Theorem 3](#thm-cont-implies-int) fails: integrability does not imply continuity. See [Figure 7](#fig-step).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > step_df <- tibble::tibble(
> >   x = c(0, 0.5, 0.5, 1),
> >   y = c(0, 0, 1, 1),
> >   segment = c("left", "left", "right", "right")
> > )
> >
> > ggplot2::ggplot() +
> >   ggplot2::geom_rect(
> >     ggplot2::aes(xmin = 0.5, xmax = 1, ymin = 0, ymax = 1),
> >     fill = "steelblue", alpha = 0.3
> >   ) +
> >   ggplot2::geom_line(
> >     data = step_df,
> >     ggplot2::aes(x = x, y = y, group = segment),
> >     linewidth = 1
> >   ) +
> >   ggplot2::geom_point(ggplot2::aes(x = 0.5, y = 0), shape = 1, size = 3) +
> >   ggplot2::geom_point(ggplot2::aes(x = 0.5, y = 1), shape = 16, size = 3) +
> >   ggplot2::scale_x_continuous(
> >     breaks = c(0, 0.5, 1),
> >     labels = c("0", "1/2", "1")
> >   ) +
> >   ggplot2::scale_y_continuous(limits = c(-0.1, 1.2)) +
> >   ggplot2::labs(x = "Input, x", y = "Output, f(x)") +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![](calculus-integration_files/figure-html/step-code-1.png)](calculus-integration_files/figure-html/step-code-1.png "Figure 7: Step function: f(x) = 0 on [0, \tfrac{1}{2}) (open circle at the jump) and f(x) = 1 on [\tfrac{1}{2}, 1] (filled circle). The shaded rectangle has area \tfrac{1}{2}, matching the integral computed in Example 19.")
> >
> > Figure 7: Step function: $f(x) = 0$ on $[0, \tfrac{1}{2})$ (open circle at the jump) and $f(x) = 1$ on $[\tfrac{1}{2}, 1]$ (filled circle). The shaded rectangle has area $\tfrac{1}{2}$, matching the integral computed in [Example 19](#exm-int-not-cont).

Together, [Theorem 2](#thm-diff-implies-cont) and [Theorem 3](#thm-cont-implies-int) establish the chain:

$$\text{differentiable on } [a, b] \;\Rightarrow\; \text{continuous on } [a, b] \;\Rightarrow\; \text{integrable on } [a, b]$$

[Example 17](#exm-cont-not-diff) and [Example 19](#exm-int-not-cont) show that neither implication reverses in general.

> **NOTE:**
>
> **Theorem 4 (Equal-width Riemann sums converge to the integral)** If $f$ is Riemann integrable on $[a, b]$ ([Definition 13](#def-integrable)), then for every choice of the sample points $x_i^*$, the equal-width Riemann sums ([Definition 15](#def-riemann-sum-equal-width)) converge to the integral:
>
> $$\lim_{n \to \infty} S_n = \int_a^b f(x)\,dx.$$

> **NOTE:**
>
> *Proof*. The $n$ equal-width subintervals form a partition of $[a, b]$ whose mesh ([Definition 9](#def-mesh)) is $(b - a)/n$, which goes to $0$ as $n \to \infty$. So $S_n$ is one of the sums in the limit that defines the integral ([Definition 12](#def-riemann-integral)), along a sequence of partitions whose mesh goes to $0$, and a limit that has the same value for every choice of partitions has that value along this sequence too.

> **NOTE:**
>
> **Example 20 (Equal-width sums for** $\int_0^1 x\,dx$) Let $f(x) = x$ on $[0, 1]$, which is continuous and so Riemann integrable ([Theorem 3](#thm-cont-implies-int)), and take each sample point at the right end of its subinterval, $x_i^* = i/n$. With $\Delta x = 1/n$:
>
> $$\begin{aligned}
> S_n
> &= \sum_{i=1}^n\frac{i}{n} \cdot\frac{1}{n}
> && \text{(equal-width Riemann sum with } x_i^* = i/n \text{)}
> \\
> &= \frac{1}{n^2} \sum_{i=1}^ni
> && \text{(factor out } 1/n^2 \text{)}
> \\
> &= \frac{1}{n^2} \cdot\frac{n(n+1)}{2}
> && \text{(sum of the first } n \text{ integers)}
> \\
> &= \frac{n+1}{2n}
> && \text{(cancel one factor of } n \text{)}
> \end{aligned}$$
>
> So $S_{10} = 0.55$, $S_{100} = 0.505$, $S_{1000} = 0.5005$, and $S_n \to \frac{1}{2}$ as $n \to \infty$. By [Theorem 4](#thm-riemann-general), $\int_0^1 x\,dx = \frac{1}{2}$.

# Definitions on this page

- [Definition 1 (Antiderivative)](#def-antiderivative)
- [Definition 2 (Indefinite integral)](#def-indefinite-integral)
- [Definition 3 (Differentiable on an interval)](#def-differentiable-on)
- [Definition 4 (Continuous function)](#def-continuous)
- [Definition 5 (Discontinuous function)](#def-discontinuous)
- [Definition 6 (Jump discontinuity)](#def-jump-discontinuity)
- [Definition 7 (Continuous on a closed interval)](#def-continuous-on-interval)
- [Definition 8](#def-partition)
- [Definition 9 (Mesh of a partition)](#def-mesh)
- [Definition 10 (Sample point)](#def-sample-point)
- [Definition 11 (Riemann sum)](#def-riemann-sum)
- [Definition 12 (Riemann integral (definite integral))](#def-riemann-integral)
- [Definition 13 (Riemann integrable)](#def-integrable)
- [Definition 14 (Integrand)](#def-integrand)
- [Definition 15 (Equal-width Riemann sum)](#def-riemann-sum-equal-width)

Back to top

## References

\[1\]

Wikipedia contributors, “Antiderivative — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Antiderivative>

\[2\]

R. Larson and B. H. Edwards, *Calculus*, 11th ed. Boston, MA: Cengage Learning, 2018. Available: <https://www.cengage.com/c/calculus-11e-larson/>

\[3\]

Wikipedia contributors, “Continuous function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Continuous_function>

\[4\]

Wikipedia contributors, “Classification of discontinuities — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Classification_of_discontinuities>

\[5\]

Wikipedia contributors, “Partition of an interval — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Partition_of_an_interval>

\[6\]

Wikipedia contributors, “Riemann sum — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Riemann_sum>

\[7\]

Wikipedia contributors, “Riemann integral — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Riemann_integral>
