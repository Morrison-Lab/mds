# The Fundamental Theorem of Calculus

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-01 18:55:07 (PST)

# 1 The accumulation function

> **NOTE:**
>
> **Definition 1 (Accumulation function)** Let $g$ be [Riemann integrable on](calculus-integration.llms.md#def-integrable) $[\alpha, \beta]$. The **accumulation function** of $g$ from $\alpha$ is the [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $G$ on $[\alpha, \beta]$ with
>
> $${G\mathopen{}\left(x\right)\mathclose{}} \stackrel{\text{def}}{=}\begin{cases}
> 0 & \text{if } x= \alpha\\
> \int_{\alpha}^{x} {g\mathopen{}\left(u\right)\mathclose{}}\,du& \text{if } x\in (\alpha, \beta]
> \end{cases} \tag{1}$$
>
> So ${G\mathopen{}\left(x\right)\mathclose{}}$ is the [integral](calculus-integration.llms.md#def-riemann-integral) of $g$ accumulated from $\alpha$ up to $x$.

> **NOTE:**
>
> **Example 1 (The accumulation function of a constant)** Let ${g\mathopen{}\left(u\right)\mathclose{}} = 2$ on $[0, 3]$, which is [Riemann integrable](calculus-integration.llms.md#def-integrable) ([Example 13 in Antiderivatives and Integrability](calculus-integration.llms.md#exm-integrable-constant)). Let $G$ be its [accumulation function](#def-accumulation-function) from $0$. The first case of [Equation 1](#eq-accumulation-function) gives ${G\mathopen{}\left(0\right)\mathclose{}} = 0$. For $x\in (0, 3]$, the computation of [Example 13 in Antiderivatives and Integrability](calculus-integration.llms.md#exm-integrable-constant), with the [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) $[0, 3]$ replaced by $[0, x]$, gives
>
> $$\begin{aligned}
> {G\mathopen{}\left(x\right)\mathclose{}}
> &= \int_0^{x} 2\,du
> && \text{(second case of }\href{#eq-accumulation-function}{\text{Equation~1}}\text{)}
> \\
> &= 2 \cdot(x- 0)
> && \text{(every Riemann sum is } 2 \text{ times the total width } x- 0 \text{)}
> \\
> &= 2 x
> && \text{(subtract)}
> \end{aligned}
> \tag{2}$$
>
> At $x= 0$, both ${G\mathopen{}\left(x\right)\mathclose{}}$ and $2 x$ are $0$, so ${G\mathopen{}\left(x\right)\mathclose{}} = 2 x$ for every $x\in [0, 3]$. The value of $G$ at $x= 1.5$ is
>
> $$\begin{aligned}
> {G\mathopen{}\left(1.5\right)\mathclose{}}
> &= 2 \cdot 1.5
> && \text{(}\href{#eq-accumulation-constant}{\text{Equation~2}}\text{ at } x= 1.5 \text{)}
> \\
> &= 3,
> && \text{(multiply)}
> \end{aligned}
> \tag{3}$$
>
> the area of a rectangle of height $2$ and width $1.5$ ([Figure 1](#fig-accumulation-constant)).
>
> Show code
>
> ``` downlit
> line_ends <- c(0, 3)
> constant_line <- tibble::tibble(input = line_ends, value = 2) |>
>   labelled::set_variable_labels(input = "Input", value = "Function value")
> constant_line |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = input, y = value) +
>   ggplot2::annotate(
>     "rect",
>     xmin = 0, xmax = 1.5, ymin = 0, ymax = 2,
>     fill = "steelblue", alpha = 0.4
>   ) +
>   ggplot2::geom_line(linewidth = 1) +
>   ggplot2::annotate(
>     "text",
>     x = 0.75, y = 1,
>     label = "area 3"
>   ) +
>   ggplot2::ylim(0, 2.5) +
>   ggplot2::theme_minimal()
> ```
>
> > **NOTE:**
> >
> > [![A horizontal line at height 2 from 0 to 3. The rectangle under it from 0 to 1.5 is shaded and labeled area 3.](calculus-ftc_files/figure-html/fig-accumulation-constant-1.png)](calculus-ftc_files/figure-html/fig-accumulation-constant-1.png "Figure 1: The accumulation function of the constant 2 at 1.5 is the shaded area.")
> >
> > Figure 1: The accumulation function of the constant 2 at 1.5 is the shaded area.

> **NOTE:**
>
> *Remark 1* (The integration variable has a letter of its own). The letter $u$ inside the [integral](calculus-integration.llms.md#def-riemann-integral) is a placeholder, renamed from $x$ so that $x$ can serve as the [upper limit](algebra-sums.llms.md#def-upper-limit).

# 2 The two parts of the theorem

> **NOTE:**
>
> **Theorem 1 (An accumulation function has the integrand as its derivative wherever the integrand is continuous)** Let $g$ be [Riemann integrable on](calculus-integration.llms.md#def-integrable) $[\alpha, \beta]$, and let $G$ be its [accumulation function](calculus-ftc.llms.md#def-accumulation-function) from $\alpha$. Let $x$ be a [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) of $[\alpha, \beta]$ at which $g$ is [continuous](calculus-integration.llms.md#def-continuous) ([from one side](calculus-derivatives.llms.md#def-one-sided-limit) only, if $x$ is an [endpoint](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval)). Then $G$ is [differentiable at](calculus-derivatives.llms.md#def-differentiable) $x$ ([from that side](calculus-derivatives.llms.md#def-one-sided-derivative) only, at an endpoint), and its [derivative](calculus-derivatives.llms.md#def-derivative) there is the value of the [integrand](calculus-integration.llms.md#def-integrand):
>
> $$G'\mathopen{}\left(x\right)\mathclose{} = {g\mathopen{}\left(x\right)\mathclose{}} \tag{4}$$
>
> [\[1, Theorem 6.20, p. 133\]](#ref-rudin1976principles)

> **NOTE:**
>
> *Proof*. Let $\varepsilon$ be a positive number ($\varepsilon> 0$). Since $g$ is [continuous at](calculus-integration.llms.md#def-continuous) $x$, there is a positive number $\delta$ such that every input in $[\alpha, \beta]$ that lies in the [open ball](https://morrison-lab.github.io/vcods/vector-calculus-hessian.html#def-ball) ${B_{\delta}\mathopen{}\left(x\right)\mathclose{}}$ has its output in the open ball ${B_{\varepsilon}\mathopen{}\left({g\mathopen{}\left(x\right)\mathclose{}}\right)\mathclose{}}$:
>
> $${g\mathopen{}\left(u\right)\mathclose{}} \in {B_{\varepsilon}\mathopen{}\left({g\mathopen{}\left(x\right)\mathclose{}}\right)\mathclose{}},
> \quad \forall u\in {B_{\delta}\mathopen{}\left(x\right)\mathclose{}} \cap [\alpha, \beta] \tag{5}$$
>
> Take a positive step $h$ that is less than $\delta$ and keeps $x+ h$ in $[\alpha, \beta]$. Then
>
> $$\begin{aligned}
> {\frac{G\mathopen{}\left(x + h\right)\mathclose{} - G\mathopen{}\left(x\right)\mathclose{}}{h}} - {g\mathopen{}\left(x\right)\mathclose{}}
> &= \frac{1}{h} \int_{x}^{x+ h} {g\mathopen{}\left(u\right)\mathclose{}}\,du- {g\mathopen{}\left(x\right)\mathclose{}}
> && \text{(integrals over adjacent intervals add)}
> \\
> &= \frac{1}{h} \int_{x}^{x+ h} \mathopen{}\left({g\mathopen{}\left(u\right)\mathclose{}} - {g\mathopen{}\left(x\right)\mathclose{}}\right)\mathclose{}\,du
> && \text{(the constant } {g\mathopen{}\left(x\right)\mathclose{}} \text{ integrates to } h \, {g\mathopen{}\left(x\right)\mathclose{}} \text{)}
> \end{aligned}
> \tag{6}$$
>
> By [Equation 5](#eq-ftc-at-continuity-point-near), the last [integrand](calculus-integration.llms.md#def-integrand) stays between $-\varepsilon$ and $\varepsilon$, so its [integral](calculus-integration.llms.md#def-riemann-integral) over an [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) of width $h$ is between $-\varepsilon h$ and $\varepsilon h$. Dividing by $h$ gives
>
> $$\mathopen{}\left|{\frac{G\mathopen{}\left(x + h\right)\mathclose{} - G\mathopen{}\left(x\right)\mathclose{}}{h}} - {g\mathopen{}\left(x\right)\mathclose{}}\right|\mathclose{} \le \varepsilon \tag{7}$$
>
> For a negative step $h$ with $\mathopen{}\left|h\right|\mathclose{} < \delta$ that keeps $x+ h$ in $[\alpha, \beta]$, the same steps on $[x+ h, x]$ lead to [Equation 7](#eq-ftc-at-continuity-point-bound) again. Since $\varepsilon$ can be any positive number, the [difference quotient](calculus-derivatives.llms.md#def-difference-quotient) has [limit](calculus-derivatives.llms.md#def-limit) ${g\mathopen{}\left(x\right)\mathclose{}}$ as $h$ approaches $0$.
>
> The proof uses three properties of the [Riemann integral](calculus-integration.llms.md#def-riemann-integral) [\[1, Theorem 6.12\]](#ref-rudin1976principles):
>
> - Integrals over adjacent intervals add.
> - The integral of a [sum](algebra-sums.llms.md#def-summation) is the sum of the integrals.
> - The integral of a function that stays between two numbers lies between those numbers times the width of the interval.

> **NOTE:**
>
> **Example 2 (The accumulation function of a step has a corner at the jump)** Let $g$ be the function on $[0, 2]$ with ${g\mathopen{}\left(u\right)\mathclose{}} = 0$ for $u< 1$ and ${g\mathopen{}\left(u\right)\mathclose{}} = 1$ for $u\ge 1$. It has a [jump discontinuity](calculus-integration.llms.md#def-jump-discontinuity) at $1$. It is [bounded](algebra-convexity.llms.md#def-bounded), and $1$ is its only discontinuity, so it is [integrable](calculus-integration.llms.md#def-integrable) [\[1, Theorem 6.10\]](#ref-rudin1976principles). Its [accumulation function](calculus-ftc.llms.md#def-accumulation-function) from $0$ is
>
> $${G\mathopen{}\left(x\right)\mathclose{}} = \begin{cases}
> 0 & \text{if } x\in [0, 1] \\
> x- 1 & \text{if } x\in (1, 2]
> \end{cases} \tag{8}$$
>
> At every [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) other than $1$, the [integrand](calculus-integration.llms.md#def-integrand) is [continuous](calculus-integration.llms.md#def-continuous), so [Theorem 1](#thm-ftc-at-continuity-point) applies: the [slope](algebra-polynomials.llms.md#def-slope) of $G$ is $0$ before $1$ and $1$ after it. [Theorem 1](#thm-ftc-at-continuity-point) does not apply at $1$, and there $G$ has no [derivative](calculus-derivatives.llms.md#def-derivative): [Figure 2](#fig-ftc-at-jump) shows a corner, where the slope changes from $0$ to $1$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > curve_names <- c("Integrand, g", "Accumulation function, G")
> > panel_curves <-
> >   tibble::tribble(
> >     ~input, ~output, ~piece, ~curve,
> >     0, 0, "before", "Integrand, g",
> >     1, 0, "before", "Integrand, g",
> >     1, 1, "after", "Integrand, g",
> >     2, 1, "after", "Integrand, g",
> >     0, 0, "whole", "Accumulation function, G",
> >     1, 0, "whole", "Accumulation function, G",
> >     2, 1, "whole", "Accumulation function, G"
> >   ) |>
> >   dplyr::mutate(curve = factor(curve, levels = curve_names)) |>
> >   labelled::set_variable_labels(input = "Input", output = "Output")
> > jump_ends <-
> >   panel_curves |>
> >   dplyr::filter(input == 1, piece != "whole")
> > end_shapes <- c(before = 1, after = 16)
> >
> > panel_curves |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = input, y = output, group = piece) +
> >   ggplot2::geom_line(linewidth = 1) +
> >   ggplot2::geom_point(
> >     data = jump_ends,
> >     ggplot2::aes(shape = piece),
> >     size = 3,
> >     show.legend = FALSE
> >   ) +
> >   ggplot2::scale_shape_manual(values = end_shapes) +
> >   ggplot2::facet_wrap(ggplot2::vars(curve)) +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![Two panels against the input from 0 to 2. The first shows a step that is 0 before 1 and 1 from 1 on. The second shows a line that stays at 0 until 1, turns a corner there, and rises to 1 at the input 2.](calculus-ftc_files/figure-html/ftc-at-jump-code-1.png)](calculus-ftc_files/figure-html/ftc-at-jump-code-1.png "Figure 2: A step and its accumulation function. The open dot marks the value that g approaches from the left at 1, and the filled dot marks {g\mathopen{}\left(1\right)\mathclose{}} = 1.")
> >
> > Figure 2: A step and its [accumulation function](calculus-ftc.llms.md#def-accumulation-function). The open dot marks the value that $g$ approaches from the left at $1$, and the filled dot marks ${g\mathopen{}\left(1\right)\mathclose{}} = 1$.

> **NOTE:**
>
> **Theorem 2 (Fundamental Theorem of Calculus, Part 1 (derivative of an integral))** Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on a closed interval](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$. Then the [accumulation function](calculus-ftc.llms.md#def-accumulation-function) $G$ of $g$ from $\alpha$ is [differentiable on](calculus-derivatives.llms.md#def-differentiable) $[\alpha, \beta]$, and its [derivative](calculus-derivatives.llms.md#def-derivative) is $g$:
>
> $$\frac{\partial}{\partial x}{G\mathopen{}\left(x\right)\mathclose{}} = {g\mathopen{}\left(x\right)\mathclose{}},
> \quad \forall x\in [\alpha, \beta] \tag{9}$$
>
> [\[2, Theorem 4.11, p. 288\]](#ref-larsonCalc11e)

> **NOTE:**
>
> *Proof*. Since $g$ is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$, it is [integrable](calculus-integration.llms.md#def-integrable) there, by [Theorem 3 in Antiderivatives and Integrability](calculus-integration.llms.md#thm-cont-implies-int), and it is [continuous at](calculus-integration.llms.md#def-continuous) every [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) of the [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) ([from one side](calculus-derivatives.llms.md#def-one-sided-limit) only, at each [endpoint](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval)). So [Theorem 1](#thm-ftc-at-continuity-point) applies at every $x\in [\alpha, \beta]$.

> **NOTE:**
>
> **Corollary 1 (The derivative of an integral with respect to its upper limit is the integrand at that limit)** Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on a closed interval](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$. Then the [derivative](calculus-derivatives.llms.md#def-derivative) $\frac{\partial}{\partial x}$ of the [integral](calculus-integration.llms.md#def-riemann-integral) of $g$ from $\alpha$ to $x$, with respect to its [upper limit](algebra-sums.llms.md#def-upper-limit) $x$, is the [integrand](calculus-integration.llms.md#def-integrand) at $x$:
>
> $$\frac{\partial}{\partial x}\int_{\alpha}^{x} {g\mathopen{}\left(u\right)\mathclose{}}\,du= {g\mathopen{}\left(x\right)\mathclose{}},
> \quad \forall x\in (\alpha, \beta] \tag{10}$$

> **NOTE:**
>
> *Proof*. Let $G$ be the [accumulation function](calculus-ftc.llms.md#def-accumulation-function) of $g$ from $\alpha$, and let $x\in (\alpha, \beta]$.
>
> $$\begin{aligned}
> \frac{\partial}{\partial x}\int_{\alpha}^{x} {g\mathopen{}\left(u\right)\mathclose{}}\,du
> &= \frac{\partial}{\partial x}{G\mathopen{}\left(x\right)\mathclose{}}
> && \text{(definition of } G\text{ on } (\alpha, \beta] \text{)}
> \\
> &= {g\mathopen{}\left(x\right)\mathclose{}}
> && \text{(Part 1 of the theorem)}
> \end{aligned}
> \tag{11}$$
>
> The first step uses [Equation 1](#eq-accumulation-function), and the second uses [Theorem 2](#thm-ftc-part1).

> **NOTE:**
>
> **Example 3 (Differentiating an integral without finding an antiderivative)** Take ${g\mathopen{}\left(u\right)\mathclose{}} = {\operatorname{exp}\mathopen{}\left\{-u^2\right\}\mathclose{}}$, which is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[0, \beta]$ for every positive $\beta$. We need no [antiderivative](calculus-integration.llms.md#def-antiderivative) of $g$: [Corollary 1](#cor-ftc-deriv-of-integral) gives the [derivative](calculus-derivatives.llms.md#def-derivative) of its [integral](calculus-integration.llms.md#def-riemann-integral) directly:
>
> $$\frac{\partial}{\partial x}\int_{0}^{x} {\operatorname{exp}\mathopen{}\left\{-u^2\right\}\mathclose{}}\,du= {\operatorname{exp}\mathopen{}\left\{-x^2\right\}\mathclose{}},
> \quad \forall x\in (0, \beta] \tag{12}$$
>
> In [Figure 3](#fig-ftc-deriv-of-integral), the integral rises quickly where the [integrand](calculus-integration.llms.md#def-integrand) is large, and levels off where the integrand is near $0$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > panel_names <- c("Integrand", "Integral from 0")
> > input_grid <- seq(0, 3, by = 0.01)
> > scaled_grid <- input_grid * sqrt(2)
> > standard_area <- pnorm(scaled_grid) - 0.5
> > integrand_height <- exp(-input_grid^2)
> > integral_height <- sqrt(pi) * standard_area
> > integrand_curve <- tibble::tibble(
> >   input = input_grid,
> >   output = integrand_height,
> >   curve = panel_names[1]
> > )
> > integral_curve <- tibble::tibble(
> >   input = input_grid,
> >   output = integral_height,
> >   curve = panel_names[2]
> > )
> >
> > integrand_curve |>
> >   dplyr::bind_rows(integral_curve) |>
> >   dplyr::mutate(curve = factor(curve, levels = panel_names)) |>
> >   labelled::set_variable_labels(input = "Input", output = "Output") |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = input, y = output) +
> >   ggplot2::geom_line(linewidth = 1) +
> >   ggplot2::facet_wrap(ggplot2::vars(curve)) +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![Two panels against the input from 0 to 3. The first shows the integrand falling from 1 toward 0. The second shows its integral from 0, which rises with slope 1 at first and levels off near 0.89.](calculus-ftc_files/figure-html/ftc-deriv-of-integral-code-1.png)](calculus-ftc_files/figure-html/ftc-deriv-of-integral-code-1.png "Figure 3: The integrand {\operatorname{exp}\mathopen{}\left\{-u^2\right\}\mathclose{}} and its integral from 0. The height of the first curve is the slope of the second.")
> >
> > Figure 3: The [integrand](calculus-integration.llms.md#def-integrand) ${\operatorname{exp}\mathopen{}\left\{-u^2\right\}\mathclose{}}$ and its [integral](calculus-integration.llms.md#def-riemann-integral) from $0$. The height of the first curve is the [slope](algebra-polynomials.llms.md#def-slope) of the second.

> **NOTE:**
>
> **Theorem 3 (Fundamental Theorem of Calculus, Part 2 (evaluation theorem))** Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on a closed interval](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$, and let $G$ be any [antiderivative](calculus-integration.llms.md#def-antiderivative) of $g$ on $[\alpha, \beta]$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $g$ over $[\alpha, \beta]$ is the net change in $G$ over that [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval):
>
> $$\int_{\alpha}^{\beta} {g\mathopen{}\left(x\right)\mathclose{}}\,dx= {G\mathopen{}\left(\beta\right)\mathclose{}} - {G\mathopen{}\left(\alpha\right)\mathclose{}} \tag{13}$$
>
> [\[2, Theorem 4.9, p. 282\]](#ref-larsonCalc11e), [\[3, Ch. 18\]](#ref-calclifesaver)

> **NOTE:**
>
> *Proof*. Let $G$ be the [accumulation function](#def-accumulation-function) of $g$ from $\alpha$. Then $G$ is also an antiderivative of $g$ on $[\alpha, \beta]$. So $G- G$ is constant:
>
> $${G\mathopen{}\left(\beta\right)\mathclose{}} - {G\mathopen{}\left(\alpha\right)\mathclose{}} = G(\beta) - G(\alpha)
> \tag{14}$$
>
> By the definition of $G$, $G(\alpha)$ is zero and $G(\beta)$ is the [integral](calculus-integration.llms.md#def-riemann-integral) of $g$ over $[\alpha, \beta]$.

> **NOTE:**
>
> *Remark 2* (Part 2 allows any antiderivative). By [Theorem 2](#thm-ftc-part1), the [accumulation function](calculus-ftc.llms.md#def-accumulation-function) of a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $g$ that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$ is one [antiderivative](calculus-integration.llms.md#def-antiderivative) of $g$. Every other antiderivative gives the same difference in [Equation 13](#eq-ftc-part2).

> **NOTE:**
>
> **Corollary 2 (The integral of a derivative is the net change of the function)** Let $G$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [differentiable on](calculus-derivatives.llms.md#def-differentiable) $[\alpha, \beta]$, with a [derivative](calculus-derivatives.llms.md#def-derivative) $G'$ that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $G'$ from $\alpha$ to $x$ is the net change in $G$ from $\alpha$ to $x$:
>
> $$\int_{\alpha}^{x} G'\mathopen{}\left(u\right)\mathclose{}\,du= {G\mathopen{}\left(x\right)\mathclose{}} - {G\mathopen{}\left(\alpha\right)\mathclose{}},
> \quad \forall x\in (\alpha, \beta] \tag{15}$$
>
> In [Leibniz notation](calculus-derivatives.llms.md#def-leibniz-notation), the same equation is
>
> $$\int_{\alpha}^{x} \frac{d G}{d u}\,du= {G\mathopen{}\left(x\right)\mathclose{}} - {G\mathopen{}\left(\alpha\right)\mathclose{}},
> \quad \forall x\in (\alpha, \beta] \tag{16}$$

> **NOTE:**
>
> *Proof*. The function $G$ is an [antiderivative](calculus-integration.llms.md#def-antiderivative) of $G'$. Apply [Theorem 3](#thm-ftc-part2) to $G'$ on the [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) $[\alpha, x]$.

> **NOTE:**
>
> **Example 4 (Finding the net change in a square from its derivative)**
>
> Take ${G\mathopen{}\left(u\right)\mathclose{}} = u^2$ on $[1, 3]$, so its [derivative](calculus-derivatives.llms.md#def-derivative) is $G'\mathopen{}\left(u\right)\mathclose{} = 2u$. By [Corollary 2](#cor-ftc-integral-of-deriv), the [integral](calculus-integration.llms.md#def-riemann-integral) of the derivative is the net change in the [square](algebra-basics.llms.md#def-square):
>
> $$\begin{aligned}
> \int_1^3 2u\,du
> &= {G\mathopen{}\left(3\right)\mathclose{}} - {G\mathopen{}\left(1\right)\mathclose{}}
> && \text{(}\href{#cor-ftc-integral-of-deriv}{\text{Corollary~2}}\text{)}
> \\
> &= 3^2 - 1^2
> && \text{(} {G\mathopen{}\left(u\right)\mathclose{}} = u^2 \text{)}
> \\
> &= 8.
> && \text{(arithmetic)}
> \end{aligned}
> \tag{17}$$

> **NOTE:**
>
> **Example 5 (FTC Part 1 visualized: accumulation function for** ${g\mathopen{}\left(u\right)\mathclose{}} = 2u$)
>
> Take ${g\mathopen{}\left(u\right)\mathclose{}} = 2u$ on $[0, 2]$. For $x\in (0, 2]$, the [accumulation function](calculus-ftc.llms.md#def-accumulation-function) from $0$ is
>
> $$\begin{aligned}
> {G\mathopen{}\left(x\right)\mathclose{}}
> &= \int_0^{x} 2u\,du
> && \text{(second case of }\href{#eq-accumulation-function}{\text{Equation~1}}\text{)}
> \\
> &= x^2 - 0^2
> && \text{(}\href{#thm-ftc-part2}{\text{Theorem~3}}\text{)}
> \\
> &= x^2,
> && \text{(subtract)}
> \end{aligned}
> \tag{18}$$
>
> where the second line uses the [antiderivative](calculus-integration.llms.md#def-antiderivative) $u^2$ of $2u$. At $x= 0$, both ${G\mathopen{}\left(x\right)\mathclose{}}$ and $x^2$ are $0$, so ${G\mathopen{}\left(x\right)\mathclose{}} = x^2$ for every $x\in [0, 2]$. The [derivative](calculus-derivatives.llms.md#def-derivative) of $G$ is
>
> $$\begin{aligned}
> G'\mathopen{}\left(x\right)\mathclose{}
> &= 2x
> && \text{(}\href{calculus-derivatives.html#thm-deriv-polynomial}{\text{Theorem~3 in Derivatives}}\text{)}
> \\
> &= {g\mathopen{}\left(x\right)\mathclose{}},
> && \text{(} {g\mathopen{}\left(u\right)\mathclose{}} = 2u\text{)}
> \end{aligned}
> \tag{19}$$
>
> as [Theorem 2](#thm-ftc-part1) predicts. [Figure 4](#fig-ftc-part1) shows $g$ and $G$ side by side. In [Figure 4 (a)](#fig-ftc-part1-left), the area under the [integrand](calculus-integration.llms.md#def-integrand) up to $x$ is ${G\mathopen{}\left(x\right)\mathclose{}}$. In [Figure 4 (b)](#fig-ftc-part1-right), the [tangent slope](calculus-derivatives.llms.md#def-tangent-line) of the accumulation function at $x$ is ${g\mathopen{}\left(x\right)\mathclose{}} = 2x$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > integrand_ends <- c(0, 2.2)
> > integrand_line <- tibble::tibble(input = integrand_ends, output = 2 * input) |>
> >   labelled::set_variable_labels(
> >     input = "Input, u",
> >     output = "Output, g(u) = 2u"
> >   )
> > focus_ends <- c(0, x_focus)
> > focus_area <- tibble::tibble(input = focus_ends, output = 2 * input)
> > limit_lines <- tibble::tibble(limit = x_marks, x = marked_limit)
> >
> > integrand_line |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = input, y = output) +
> >   ggplot2::geom_line(linewidth = 1) +
> >   ggplot2::geom_area(data = focus_area, fill = "steelblue", alpha = 0.4) +
> >   ggplot2::geom_vline(
> >     data = limit_lines,
> >     ggplot2::aes(xintercept = limit, color = x),
> >     linetype = "dashed", linewidth = 0.6
> >   ) +
> >   ggplot2::theme_minimal() +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > [![A straight line through the origin with slope 2. The triangle under it from 0 to 1.5 is shaded, and dashed vertical lines stand at 1, 1.5 and 2.](calculus-ftc_files/figure-html/ftc-part1-left-code-1.png)](calculus-ftc_files/figure-html/ftc-part1-left-code-1.png "Figure 4 (a): The integrand. The shaded area, from 0 to 1.5, is {G\mathopen{}\left(1.5\right)\mathclose{}}, or 2.25, and the vertical lines mark the upper limits 1, 1.5, 2.")
> >
> > \(a\) The [integrand](calculus-integration.llms.md#def-integrand). The shaded area, from $0$ to 1.5, is ${G\mathopen{}\left(1.5\right)\mathclose{}}$, or 2.25, and the vertical lines mark the [upper limits](algebra-sums.llms.md#def-upper-limit) 1, 1.5, 2.
> >
> > Show code
> >
> > ``` downlit
> > curve_inputs <- seq(0, 2.2, length.out = 100)
> > accumulation_curve <- tibble::tibble(limit = curve_inputs, area = limit^2) |>
> >   labelled::set_variable_labels(
> >     limit = "Upper limit, x",
> >     area = "Accumulated area, G(x) = x\u00b2"
> >   )
> > tangent_segments <- tibble::tibble(
> >   limit = x_marks,
> >   area = limit^2,
> >   slope = 2 * limit,
> >   x = marked_limit
> > )
> >
> > accumulation_curve |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = limit, y = area) +
> >   ggplot2::geom_line(linewidth = 1) +
> >   ggplot2::geom_point(
> >     data = tangent_segments,
> >     ggplot2::aes(color = x),
> >     size = 3
> >   ) +
> >   ggplot2::geom_segment(
> >     data = tangent_segments,
> >     ggplot2::aes(
> >       x = limit - 0.3, xend = limit + 0.3,
> >       y = area - 0.3 * slope, yend = area + 0.3 * slope,
> >       color = x
> >     ),
> >     linewidth = 0.8
> >   ) +
> >   ggplot2::theme_minimal() +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > [![A parabola that rises from the origin, with a point and a short tangent segment at 1, 1.5 and 2. Each segment is steeper than the one before.](calculus-ftc_files/figure-html/ftc-part1-right-code-1.png)](calculus-ftc_files/figure-html/ftc-part1-right-code-1.png "Figure 4 (b): The accumulation function. The tangent line at each marked x has slope 2x.")
> >
> > \(b\) The [accumulation function](calculus-ftc.llms.md#def-accumulation-function). The [tangent line](calculus-derivatives.llms.md#def-tangent-line) at each marked $x$ has [slope](algebra-polynomials.llms.md#def-slope) $2x$.
> >
> > Figure 4: The [integrand](calculus-integration.llms.md#def-integrand) ${g\mathopen{}\left(u\right)\mathclose{}} = 2u$ and its [accumulation function](calculus-ftc.llms.md#def-accumulation-function) ${G\mathopen{}\left(x\right)\mathclose{}} = x^2$.

> **NOTE:**
>
> *Remark 3* (Books number the two parts differently). In Larson and Edwards [\[2, p. 282\]](#ref-larsonCalc11e), the Fundamental Theorem of Calculus is [the evaluation theorem](calculus-ftc.llms.md#thm-ftc-part2), and the Second Fundamental Theorem of Calculus on p. 288 is [the derivative of an integral](calculus-ftc.llms.md#thm-ftc-part1). So the first part here comes second in that book.

The two parts of the FTC together express that **differentiation and integration are inverse operations**:

- Part 1: differentiating the [integral](calculus-integration.llms.md#def-riemann-integral) of $g$ recovers $g$, as [Corollary 1](#cor-ftc-deriv-of-integral) states.
- Part 2: the integral of $g$ over $[\alpha, \beta]$ is the difference of any [antiderivative](calculus-integration.llms.md#def-antiderivative)’s values at the endpoints ([Equation 13](#eq-ftc-part2)), so integrating the [derivative](calculus-derivatives.llms.md#def-derivative) of $G$ recovers the net change in $G$, as [Corollary 2](#cor-ftc-integral-of-deriv) states.

The standard form of the FTC assumes that $g$ is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$. This condition is [sufficient](https://morrison-lab.github.io/mcs/chapters/propositional-logic.html#def-sufficient-condition) but not necessary: [Theorem 1](#thm-ftc-at-continuity-point) needs $g$ to be [integrable](calculus-integration.llms.md#def-integrable) on $[\alpha, \beta]$, and [continuous](calculus-integration.llms.md#def-continuous) only at the [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) where we differentiate. Since differentiability implies continuity ([Theorem 2 in Antiderivatives and Integrability](calculus-integration.llms.md#thm-diff-implies-cont)), the FTC applies in particular whenever $g$ is [differentiable](calculus-derivatives.llms.md#def-differentiable), a common situation in applied statistics.

# 3 Evaluating definite integrals

> **NOTE:**
>
> **Definition 2 (Evaluation bracket)** For a function $F$ and numbers $a$ and $b$ where $F$ is defined, the **evaluation bracket** is the difference
>
> $$\mathopen{}\left[F(t)\right]\mathclose{}_{t=a}^{t=b} \stackrel{\text{def}}{=}F(b) - F(a).$$
>
> When the variable is clear from the context, it is written $\mathopen{}\left[F(t)\right]\mathclose{}_a^b$. Computing $F(b) - F(a)$ from the bracket is called **evaluating at the limits** (the [limits of integration](algebra-sums.llms.md#def-limits-of-integration) $a$ and $b$).

> **NOTE:**
>
> **Example 6 (Evaluating** $\int_1^3 2t\,dt$ with a bracket) $F(t) = t^2$ is an antiderivative of $f(t) = 2t$, since $\frac{\partial}{\partial t} t^2 = 2t$, so
>
> $$\begin{aligned}
> \int_1^3 2t\,dt
> &= \mathopen{}\left[t^2\right]\mathclose{}_{t=1}^{t=3}
> && \text{(FTC Part 2)}
> \\
> &= 3^2 - 1^2
> && \text{(definition of the evaluation bracket)}
> \\
> &= 9 - 1
> && \text{(square)}
> \\
> &= 8
> && \text{(subtract)}
> \end{aligned}$$

> **NOTE:**
>
> *Remark 4* (The evaluation bracket and the Fundamental Theorem of Calculus). With the [evaluation theorem](calculus-ftc.llms.md#thm-ftc-part2), if $g$ is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$, any [antiderivative](calculus-integration.llms.md#def-antiderivative) $G$ of $g$ on $[\alpha, \beta]$ gives
>
> $$\int_{\alpha}^{\beta} {g\mathopen{}\left(u\right)\mathclose{}}\,du= \mathopen{}\left[{G\mathopen{}\left(u\right)\mathclose{}}\right]\mathclose{}_{u=\alpha}^{u=\beta} \tag{20}$$

> **NOTE:**
>
> **Example 7 (The area under a fitted concentration curve)** The [`Theoph`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/Theoph.html) data in R hold the concentration of the drug theophylline in the blood of 12 people, in milligrams per liter. For the first person, the concentration was highest in the sample at hour 1.12, and it fell in every later sample until the last one, at hour 24.37. R’s [`lm()`](https://rdrr.io/r/stats/lm.html) function fits a line to the [natural logarithms](algebra-exponentials.llms.md#def-natural-log) of those 8 concentrations. The [exponential function](algebra-exponentials.llms.md#def-exponential-function) of that line is a curve of [exponential decay](calculus-exponential-growth.llms.md#def-exponential-decay). With its numbers rounded, the concentration $x$ hours after the dose is about
>
> $${g\mathopen{}\left(x\right)\mathclose{}} = 10.7 \, {\operatorname{exp}\mathopen{}\left\{-0.05 x\right\}\mathclose{}}.
> \tag{21}$$
>
> The area under this curve is the [definite integral](calculus-integration.llms.md#def-riemann-integral) of $g$. [Theorem 1 in Exponential Growth and Decay](calculus-exponential-growth.llms.md#thm-exponential-rate) shows that the [derivative](calculus-derivatives.llms.md#def-derivative) of $g$ is $-0.05$ times $g$, so dividing $g$ by $-0.05$ gives an [antiderivative](calculus-integration.llms.md#def-antiderivative) of $g$:
>
> $${G\mathopen{}\left(x\right)\mathclose{}} = -\frac{10.7}{0.05} \, {\operatorname{exp}\mathopen{}\left\{-0.05 x\right\}\mathclose{}}.
> \tag{22}$$
>
> The [evaluation theorem](#thm-ftc-part2) then gives the area from hour 1.12 to hour 24.37:
>
> $$\begin{aligned}
> &\int_{1.12}^{24.37} {g\mathopen{}\left(x\right)\mathclose{}} \, dx
> \\
> &\quad= \mathopen{}\left[{G\mathopen{}\left(x\right)\mathclose{}}\right]\mathclose{}_{1.12}^{24.37}
> && \text{(FTC)}
> \\
> &\quad= {G\mathopen{}\left(24.37\right)\mathclose{}} - {G\mathopen{}\left(1.12\right)\mathclose{}}
> && \text{(evaluate)}
> \\
> &\quad\approx -63.3 - (-202.3)
> && \text{(substitute)}
> \\
> &\quad\approx 139
> && \text{(subtract)}
> \end{aligned}
> \tag{23}$$
>
> The unit of this area is milligrams per liter times hours. [Figure 5](#fig-ftc-theophylline) shades the area.
>
> The samples alone give only [Riemann sums](calculus-integration.llms.md#def-riemann-sum) over the same hours, such as 163 from the left ends and 122 from the right ends. The area under the curve is between those two Riemann sums.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > curve_hours <- seq(start_hour, end_hour, length.out = 201)
> > curve_heights <- height * exp(-rate * curve_hours)
> > curve <- tibble::tibble(
> >   hours = curve_hours,
> >   concentration = curve_heights
> > )
> > hours_label <- "Hours after the dose"
> > concentration_label <- "Concentration (mg/L)"
> >
> > curve |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = hours,
> >     y = concentration
> >   ) +
> >   ggplot2::geom_area(fill = "grey80") +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_point(
> >     data = falling,
> >     mapping = ggplot2::aes(
> >       x = Time,
> >       y = conc
> >     ),
> >     colour = "firebrick"
> >   ) +
> >   ggplot2::xlab(hours_label) +
> >   ggplot2::ylab(concentration_label)
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > # the first person in R's Theoph data, from the highest sample on
> > hours = np.array([1.12, 2.02, 3.82, 5.1, 7.03, 9.05, 12.12, 24.37])
> > concentration = np.array(
> >     [10.5, 9.66, 8.58, 8.36, 7.47, 6.89, 5.94, 3.28]
> > )
> >
> > # fit a line to the logarithm of the concentration
> > log_concentration = np.log(concentration)
> > slope, intercept = np.polyfit(hours, log_concentration, 1)
> > fitted_height = np.exp(intercept)
> > height = round(fitted_height, 1)
> > rate = -round(slope, 2)
> >
> > curve_hours = np.linspace(hours[0], hours[-1], 201)
> > curve_heights = height * np.exp(-rate * curve_hours)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.6), layout="constrained")
> > area = ax.fill_between(curve_hours, curve_heights, color="0.8")
> > curve = ax.plot(curve_hours, curve_heights, color="black")
> > points = ax.scatter(
> >     hours, concentration, color="firebrick", zorder=3
> > )
> > hours_name = ax.set_xlabel("Hours after the dose")
> > concentration_name = ax.set_ylabel("Concentration (mg/L)")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Eight points that fall from 10.5 at about hour 1 to about 3.3 at about hour 24. A curve passes close to all of them, and the region between the curve and the horizontal axis is shaded.](calculus-ftc_files/figure-html/ftc-theophylline-r-1.png)](calculus-ftc_files/figure-html/ftc-theophylline-r-1.png "Figure 5: The 8 samples (red), the curve in Equation 21, and the area under it (gray).")
> >
> > ## Python
> >
> > [![Eight points that fall from 10.5 at about hour 1 to about 3.3 at about hour 24. A curve passes close to all of them, and the region between the curve and the horizontal axis is shaded.](calculus-ftc_files/figure-html/ftc-theophylline-python-1.png)](calculus-ftc_files/figure-html/ftc-theophylline-python-1.png "Figure 5: The 8 samples (red), the curve in Equation 21, and the area under it (gray).")
> >
> > Figure 5: The 8 samples (red), the curve in [Equation 21](#eq-theophylline-decay), and the area under it (gray).

> **NOTE:**
>
> **Exercise 1 (Definite integral of a polynomial)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.31.
>
> Evaluate the integral:
>
> $$\int_0^1 (x^4 + x^2 + 1)\,dx$$

> **NOTE:**
>
> *Solution 1*. Integrate term by term using the power rule for integration:
>
> $$\begin{aligned}
> \int_0^1 (x^4 + x^2 + 1)\,dx &= \mathopen{}\left[\frac{x^5}{5} + \frac{x^3}{3} + x\right]\mathclose{}_0^1
> \\
> &= \mathopen{}\left(\frac{1}{5} + \frac{1}{3} + 1\right)\mathclose{} - 0 \\
> &= \frac{3 + 5 + 15}{15} \\
> &= \frac{23}{15}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 2 (Integral of a perfect square)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.32.
>
> Evaluate the integral:
>
> $$\int_0^1 (x^2 + 2x + 1)\,dx$$

> **NOTE:**
>
> *Solution 2*. Notice that the integrand is a perfect square: $x^2 + 2x + 1 = (x + 1)^2$.
>
> With substitution $u = x + 1$ (where $du = dx$):
>
> $$\begin{aligned}
> \int_0^1 (x + 1)^2\,dx
> &= \mathopen{}\left[\frac{(x + 1)^3}{3}\right]\mathclose{}_0^1 \\
> &= \frac{2^3}{3} - \frac{1^3}{3} \\
> &= \frac{8 - 1}{3} \\
> &= \frac{7}{3}
> \end{aligned}$$
>
> *Alternative (term by term):*
>
> $$\begin{aligned}
> \mathopen{}\left[\frac{x^3}{3} + x^2 + x\right]\mathclose{}_0^1
> &= \frac{1}{3} + 1 + 1 \\
> &= \frac{7}{3}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 3 (Integral of a composite power)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.33.
>
> Evaluate the integral:
>
> $$\int_0^1 (x^2 + 2x + 1)^2\,dx$$

> **NOTE:**
>
> *Solution 3*. Recognize that $x^2 + 2x + 1 = (x + 1)^2$, so the integrand is:
>
> $$\begin{aligned}
> (x^2 + 2x + 1)^2
> &= \mathopen{}\left[(x + 1)^2\right]\mathclose{}^2 \\
> &= (x + 1)^4
> \end{aligned}$$
>
> Using the substitution $u = x + 1$ with $du = dx$:
>
> $$\begin{aligned}
> \int_0^1 (x + 1)^4\,dx
> &= \mathopen{}\left[\frac{(x + 1)^5}{5}\right]\mathclose{}_0^1 \\
> &= \frac{2^5 - 1^5}{5} \\
> &= \frac{32 - 1}{5} \\
> &= \frac{31}{5}
> \end{aligned}$$
>
> *Remark:* Do not mistakenly write $\int (x^2 + 2x + 1)^2\,dx = \frac{(x^2 + 2x + 1)^3}{3}$; that formula requires the derivative of the inside function ($2x + 2$) to be present as a factor in the integrand.

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has videos on evaluating definite integrals:
>
> - [Definite Integrals](https://www.youtube.com/watch?v=lhtoBu51N7k&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Definite Integral Exercise](https://www.youtube.com/watch?v=kSZWX3j2u2U&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

# 4 Integrals of odd and even functions

> **NOTE:**
>
> **Theorem 4 (The integral of an odd function over a symmetric interval is zero)** Let $a$ be a positive number, and let $f$ be an [odd function](algebra-polynomials.llms.md#def-odd-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-a, a]$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $f$ over $[-a, a]$ is zero:
>
> $$\int_{-a}^{a} f(x)\,dx = 0.
> \tag{24}$$
>
> [\[5\]](#ref-wikipedia_even_odd_functions)

> **NOTE:**
>
> *Proof*. By [Theorem 2](#thm-ftc-part1), $f$ has an [antiderivative](calculus-integration.llms.md#def-antiderivative) $F$ on $[-a, a]$: its [accumulation function](#def-accumulation-function) from $-a$. Let $G(x) = F(-x)$ for $x \in [-a, a]$. By the [chain rule](calculus-derivatives.llms.md#thm-chain-rule), with [inner function](https://morrison-lab.github.io/mcs/functions.html#def-inner-function) $x \mapsto -x$,
>
> $$\begin{aligned}
> G'(x) &= -F'(-x) \\
> &= -f(-x) \\
> &= f(x),
> \end{aligned}
> \tag{25}$$
>
> where the last step uses [Equation 24 in Polynomials, Affine Functions and Series](algebra-polynomials.llms.md#eq-odd-function). So $G$ is also an antiderivative of $f$ on $[-a, a]$. Let $I$ denote the [integral](calculus-integration.llms.md#def-riemann-integral) in [Equation 24](#eq-integral-odd-function). Applying [Theorem 3](#thm-ftc-part2) once with $F$ and once with $G$ gives
>
> $$\begin{aligned}
> I &= G(a) - G(-a) \\
> &= F(-a) - F(a) \\
> &= -\mathopen{}\left(F(a) - F(-a)\right)\mathclose{} \\
> &= -I.
> \end{aligned}
> \tag{26}$$
>
> So $2I = 0$, and $I = 0$.

> **NOTE:**
>
> **Example 8 (The integral of** $x^3$ over ${\mathopen{}\left[-2, 2\right]\mathclose{}}$) The cube function $f(x) = x^3$ is an [odd function](algebra-polynomials.llms.md#def-odd-function), as [the example on the polynomials page](algebra-polynomials.llms.md#exm-odd-function) shows, and is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-2, 2]$, so [Theorem 4](#thm-integral-odd-function) gives $\int_{-2}^{2} x^3\,dx = 0$ without computing an [antiderivative](calculus-integration.llms.md#def-antiderivative). [Theorem 3](#thm-ftc-part2) confirms the value, with the antiderivative $x^4 / 4$:
>
> $$\begin{aligned}
> \int_{-2}^{2} x^3\,dx &= \mathopen{}\left[\frac{x^4}{4}\right]\mathclose{}_{-2}^{2} \\
> &= \frac{16}{4} - \frac{16}{4} \\
> &= 0.
> \end{aligned}
> \tag{27}$$

> **NOTE:**
>
> **Theorem 5 (The integral of an even function over a symmetric interval is twice its integral over the right half)** Let $a$ be a positive number, and let $f$ be an [even function](algebra-polynomials.llms.md#def-even-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-a, a]$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $f$ over $[-a, a]$ is twice its integral over $[0, a]$:
>
> $$\int_{-a}^{a} f(x)\,dx = 2 \int_{0}^{a} f(x)\,dx.
> \tag{28}$$
>
> [\[5\]](#ref-wikipedia_even_odd_functions)

> **NOTE:**
>
> *Proof*. By [Theorem 2](#thm-ftc-part1), $f$ has an [antiderivative](calculus-integration.llms.md#def-antiderivative) $F$ on $[-a, a]$: its [accumulation function](#def-accumulation-function) from $-a$. Let $G(x) = -F(-x)$ for $x \in [-a, a]$. By the [chain rule](calculus-derivatives.llms.md#thm-chain-rule), with [inner function](https://morrison-lab.github.io/mcs/functions.html#def-inner-function) $x \mapsto -x$,
>
> $$\begin{aligned}
> G'(x) &= F'(-x) \\
> &= f(-x) \\
> &= f(x),
> \end{aligned}
> \tag{29}$$
>
> where the last step uses [Equation 22 in Polynomials, Affine Functions and Series](algebra-polynomials.llms.md#eq-even-function). So $G$ is also an antiderivative of $f$ on $[-a, a]$. Applying [Theorem 3](#thm-ftc-part2) on $[-a, 0]$ once with $F$ and once with $G$ gives
>
> $$\begin{aligned}
> F(0) - F(-a) &= G(0) - G(-a) \\
> &= -F(0) + F(a) \\
> &= F(a) - F(0).
> \end{aligned}
> \tag{30}$$
>
> Then, by [Theorem 3](#thm-ftc-part2) on $[-a, a]$ and on $[0, a]$,
>
> $$\begin{aligned}
> \int_{-a}^{a} f(x)\,dx &= F(a) - F(-a) \\
> &= \mathopen{}\left(F(a) - F(0)\right)\mathclose{} + \mathopen{}\left(F(0) - F(-a)\right)\mathclose{} \\
> &= 2 \mathopen{}\left(F(a) - F(0)\right)\mathclose{} \\
> &= 2 \int_{0}^{a} f(x)\,dx,
> \end{aligned}
> \tag{31}$$
>
> where the third line uses [Equation 30](#eq-integral-even-function-halves).

> **NOTE:**
>
> **Example 9 (The integral of** $x^2$ over ${\mathopen{}\left[-1, 1\right]\mathclose{}}$) The [square](algebra-basics.llms.md#def-square) function $f(x) = x^2$ is an [even function](algebra-polynomials.llms.md#def-even-function), as [the example on the polynomials page](algebra-polynomials.llms.md#exm-even-function) shows, and is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-1, 1]$, so [Theorem 5](#thm-integral-even-function) gives
>
> $$\begin{aligned}
> \int_{-1}^{1} x^2\,dx &= 2 \int_{0}^{1} x^2\,dx \\
> &= 2 \mathopen{}\left[\frac{x^3}{3}\right]\mathclose{}_{0}^{1} \\
> &= 2 \cdot\frac{1}{3} \\
> &= \frac{2}{3}.
> \end{aligned}
> \tag{32}$$
>
> [Theorem 3](#thm-ftc-part2) on the whole [interval](https://morrison-lab.github.io/mcs/sets.html#def-interval) gives the same value: $\mathopen{}\left[x^3 / 3\right]\mathclose{}_{-1}^{1} = 1/3 - (-1/3) = 2/3$.

> **NOTE:**
>
> **Exercise 4 (Integral of odd trigonometric functions)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.34.
>
> Evaluate the integral:
>
> $$\int_{-\pi/2}^{\pi/2} (\sin^3 x \cos x + \sin x \cos x)\,dx$$

> **NOTE:**
>
> *Solution 4*. Because $\sin(-x) = -\sin x$ and $\cos(-x) = \cos x$:
>
> $$\sin^3(-x)\cos(-x) + \sin(-x)\cos(-x) = -\sin^3 x \cos x - \sin x \cos x$$
>
> The [integrand](calculus-integration.llms.md#def-integrand) is an [odd function](algebra-polynomials.llms.md#def-odd-function). It is [continuous](calculus-integration.llms.md#def-continuous), so [its integral over the symmetric interval](#thm-integral-odd-function) $[-\pi/2, \pi/2]$ is zero:
>
> $$\int_{-\pi/2}^{\pi/2} (\sin^3 x \cos x + \sin x \cos x)\,dx = 0$$
>
> *Alternative (by substitution):* Set $u = \sin x$, so $du = \cos x\,dx$. As $x$ ranges from $-\pi/2$ to $\pi/2$, $u$ ranges from $-1$ to $1$:
>
> $$\begin{aligned}
> \int_{-1}^1 (u^3 + u)\,du
> &= \mathopen{}\left[\frac{u^4}{4} + \frac{u^2}{2}\right]\mathclose{}_{-1}^1 \\
> &= \mathopen{}\left(\frac{1}{4} + \frac{1}{2}\right)\mathclose{} - \mathopen{}\left(\frac{1}{4} + \frac{1}{2}\right)\mathclose{} \\
> &= 0
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 5 (Separating even and odd parts of a polynomial)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.35.
>
> Evaluate the integral:
>
> $$\int_{-4}^4 (x^3 + 6x^2 - 2x - 3)\,dx$$

> **NOTE:**
>
> *Solution 5*. Split the [integrand](calculus-integration.llms.md#def-integrand) into its odd part $x^3 - 2x$, an [odd function](algebra-polynomials.llms.md#def-odd-function), and its even part $6x^2 - 3$, an [even function](algebra-polynomials.llms.md#def-even-function). [The odd part integrates to zero](#thm-integral-odd-function):
>
> $$\int_{-4}^4 (x^3 - 2x)\,dx = 0$$
>
> [The integral of the even part is twice its integral over the half-interval](#thm-integral-even-function) $[0, 4]$:
>
> $$\begin{aligned}
> \int_{-4}^4 (6x^2 - 3)\,dx
> &= 2\int_0^4 (6x^2 - 3)\,dx \\
> &= 2\mathopen{}\left[2x^3 - 3x\right]\mathclose{}_0^4 \\
> &= 2\mathopen{}\left[2(64) - 3(4)\right]\mathclose{} \\
> &= 2(128 - 12) \\
> &= 232
> \end{aligned}$$

# 5 Substitution and integration by parts

> **NOTE:**
>
> **Exercise 6 (Substitution leading to a natural logarithm)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.36.
>
> Evaluate the integral:
>
> $$\int_0^1 \frac{x}{1 + x^2}\,dx$$

> **NOTE:**
>
> *Solution 6*. Let $u = 1 + x^2$. Then $du = 2x\,dx$, so $x\,dx = \frac{1}{2}du$.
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
> *Remark:* When using $u$-substitution with definite integrals, the transformation $x \mapsto u(x)$ must be one-to-one on the domain of integration.

> **NOTE:**
>
> **Exercise 7 (Substitution with a polynomial power)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.37.
>
> Evaluate the integral:
>
> $$\int_0^3 (x^3 + 3x)^8 (x^2 + 1)\,dx$$

> **NOTE:**
>
> *Solution 7*. Let $u = x^3 + 3x$. Then:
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
> **Exercise 8 (Substitution with a trigonometric integrand)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.38.
>
> Evaluate the integral:
>
> $$\int_0^2 x\cos(3x^2)\,dx$$

> **NOTE:**
>
> *Solution 8*. Let $u = 3x^2$. Then $du = 6x\,dx$, meaning $x\,dx = \frac{du}{6}$.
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
> **Exercise 9 (Improper Gaussian-kernel integral)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.39.
>
> Evaluate the improper integral:
>
> $$\int_0^\infty x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{4}\right\}\mathclose{}}\,dx$$

> **NOTE:**
>
> *Solution 9*. Let $u = x^2/4$. Then $du = \frac{x}{2}\,dx$, so $x\,dx = 2\,du$.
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

> **NOTE:**
>
> **Exercise 10 (Integration by parts with an exponential factor)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.40.
>
> Evaluate the integral:
>
> $$\int_a^b x^3 {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\,dx$$

> **NOTE:**
>
> *Solution 10*. Factor the integrand as $x^2 \cdot\mathopen{}\left(x {\operatorname{exp}\mathopen{}\left\{-x^2/2\right\}\mathclose{}}\right)\mathclose{}$. Set:
>
> $$u = x^2, \qquad dv = x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\,dx$$
>
> Then $du = 2x\,dx$ and $v = -{\operatorname{exp}\mathopen{}\left\{-x^2/2\right\}\mathclose{}}$.
>
> Using integration by parts ($\int u\,dv = uv - \int v\,du$):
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

# 6 Densities and distribution functions

> **NOTE:**
>
> **Example 10 (CDF and PDF of the exponential distribution)** In what follows, $f$ denotes the PDF and $F$ the CDF — the same letters as the antiderivative pair in [Definition 1 in Antiderivatives and Integrability](calculus-integration.llms.md#def-antiderivative), because the FTC will show $F$ is exactly an antiderivative of $f$.
>
> Let $T$ be a [random variable](https://morrison-lab.github.io/pds/random-variables.html#def-random-variable) with the [exponential distribution](https://morrison-lab.github.io/pds/random-variables.html#def-exponential) with rate ${\lambda}> 0$. Its [probability density function (PDF)](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) is [\[6, Sec. II, p. 295, “Survival and Hazard Functions for Selected Distributions”\]](#ref-kleinbaum2012survival):
>
> $$f(t) = {\lambda}\text{e}^{-{\lambda}t}, \quad t \ge 0$$
>
> **FTC Part 2** gives the [cumulative distribution function (CDF)](https://morrison-lab.github.io/pds/random-variables.html#def-cdf), $F(t) = P(T \le t)$, from the PDF. Apply the $\text{e}^{cx}$ rule from [Theorem 1 in Antiderivatives and Integrability](calculus-integration.llms.md#thm-integral-rules) with $c = -{\lambda}$ to antidifferentiate the integrand:
>
> $$\begin{aligned}
> F(t)
> &= \int_0^t {\lambda}\text{e}^{-{\lambda}u}\,du
> && \text{(the CDF integrates the PDF)}
> \\
> &= \mathopen{}\left[{\lambda}\cdot\frac{1}{-{\lambda}}\text{e}^{-{\lambda}u}\right]\mathclose{}_{u=0}^{u=t}
> && \text{(FTC Part 2, with the } \text{e}^{cx} \text{ rule)}
> \\
> &= \mathopen{}\left[(-1)\text{e}^{-{\lambda}u}\right]\mathclose{}_{u=0}^{u=t}
> && \text{(} {\lambda}/ (-{\lambda}) = -1 \text{)}
> \\
> &= \mathopen{}\left[-\text{e}^{-{\lambda}u}\right]\mathclose{}_{u=0}^{u=t}
> && \text{(multiply by } -1 \text{)}
> \\
> &= -\text{e}^{-{\lambda}t} - \mathopen{}\left(-\text{e}^{0}\right)\mathclose{}
> && \text{(evaluate at the limits)}
> \\
> &= -\text{e}^{-{\lambda}t} - (-1)
> && \text{(} \text{e}^{0} = 1 \text{)}
> \\
> &= 1 - \text{e}^{-{\lambda}t}
> && \text{(rearrange)}
> \end{aligned}$$
>
> **FTC Part 1** recovers the PDF from the CDF:
>
> $$\begin{aligned}
> \frac{\partial}{\partial t} F(t)
> &= \frac{\partial}{\partial t}\mathopen{}\left(1 - \text{e}^{-{\lambda}t}\right)\mathclose{}
> && \text{(substitute } F \text{)}
> \\
> &= \frac{\partial}{\partial t} 1 - \frac{\partial}{\partial t} \text{e}^{-{\lambda}t}
> && \text{(derivative of a difference)}
> \\
> &= 0 - \frac{\partial}{\partial t} \text{e}^{-{\lambda}t}
> && \text{(constant rule)}
> \\
> &= 0 - \text{e}^{-{\lambda}t} \cdot\frac{\partial}{\partial t}(-{\lambda}t)
> && \text{(chain rule, with inner function } -{\lambda}t \text{)}
> \\
> &= 0 - \text{e}^{-{\lambda}t} \cdot(-{\lambda})
> && \text{(constant multiple rule)}
> \\
> &= {\lambda}\text{e}^{-{\lambda}t}
> && \text{(simplify)}
> \\
> &= f(t)
> && \text{(definition of } f \text{)}
> \end{aligned}$$
>
> For a concrete instance: with ${\lambda}= 1$, the probability that $T \le 2$ is:
>
> $$\begin{aligned}
> F(2)
> &= 1 - \text{e}^{-1 \cdot 2} \\
> &= 1 - \text{e}^{-2} \\
> &\approx 1 - 0.135 \\
> &= 0.865
> \end{aligned}$$
>
> See [Figure 6](#fig-exp-pdf-cdf).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > ggplot2::ggplot() +
> >   ggplot2::geom_area(
> >     data = tibble::tibble(t = seq(0, t_focus, length.out = 300)),
> >     ggplot2::aes(x = t, y = lambda * exp(-lambda * t)),
> >     fill = "steelblue", alpha = 0.4
> >   ) +
> >   ggplot2::geom_function(
> >     fun = \(t) lambda * exp(-lambda * t),
> >     xlim = c(0, t_max), linewidth = 1
> >   ) +
> >   ggplot2::labs(x = "Time, t", y = "Density, f(t)") +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![](calculus-ftc_files/figure-html/exp-pdf-cdf-pdf-code-1.png)](calculus-ftc_files/figure-html/exp-pdf-cdf-pdf-code-1.png "Figure 6 (a): PDF with {\lambda}= 1; shaded area equals F(2) \approx 0.865.")
> >
> > \(a\) PDF with ${\lambda}= 1$; shaded area equals $F(2) \approx 0.865$.
> >
> > Show code
> >
> > ``` downlit
> > ggplot2::ggplot() +
> >   ggplot2::geom_function(
> >     fun = \(t) 1 - exp(-lambda * t),
> >     xlim = c(0, t_max), linewidth = 1
> >   ) +
> >   ggplot2::geom_point(
> >     ggplot2::aes(x = t_focus, y = F_at_focus),
> >     size = 3, color = "steelblue"
> >   ) +
> >   ggplot2::geom_segment(
> >     ggplot2::aes(x = t_focus, xend = t_focus, y = 0, yend = F_at_focus),
> >     linetype = "dashed", color = "steelblue"
> >   ) +
> >   ggplot2::geom_segment(
> >     ggplot2::aes(x = 0, xend = t_focus, y = F_at_focus, yend = F_at_focus),
> >     linetype = "dashed", color = "steelblue"
> >   ) +
> >   ggplot2::labs(x = "Time, t", y = "Cumulative probability, F(t)") +
> >   ggplot2::theme_minimal()
> > ```
> >
> > [![](calculus-ftc_files/figure-html/exp-pdf-cdf-cdf-code-1.png)](calculus-ftc_files/figure-html/exp-pdf-cdf-cdf-code-1.png "Figure 6 (b): CDF with {\lambda}= 1; point marks F(2) \approx 0.865.")
> >
> > \(b\) CDF with ${\lambda}= 1$; point marks $F(2) \approx 0.865$.
> >
> > Figure 6: Exponential distribution with ${\lambda}= 1$. Left: the PDF $f(t) = {\lambda}\text{e}^{-{\lambda}t}$; the shaded area under the curve from $0$ to $2$ equals $F(2) \approx 0.865$. Right: the CDF $F(t) = 1 - \text{e}^{-{\lambda}t}$; the dashed lines mark the value $F(2)$ computed via FTC Part 2.

> **NOTE:**
>
> **Exercise 11 (Convolution of two uniform densities)** Adapted from Miller [\[4\]](#ref-problifesavercalc), Question 1.1.41.
>
> Let $f(x) = \mathbb{1}_{[0, 1]}(x)$ be the indicator of the unit interval:
>
> $$f(x) = \begin{cases} 1 & \text{if } x \in [0, 1] \\ 0 & \text{otherwise} \end{cases}$$
>
> Evaluate the convolution:
>
> $$(f * f)(x) = \int_{-\infty}^\infty f(t)f(x - t)\,dt$$
>
> for all $x \in \mathbb{R}$.

> **NOTE:**
>
> *Solution 11*. The integrand $f(t)f(x - t)$ equals $1$ when both $t \in [0, 1]$ and $x - t \in [0, 1]$, and equals $0$ otherwise.
>
> The condition $0 \le x - t \le 1$ rearranges to:
>
> $$x - 1 \le t \le x$$
>
> For this interval to overlap with $t \in [0, 1]$, we must have $x \ge 0$ and $x - 1 \le 1$, meaning $0 \le x \le 2$. Outside $[0, 2]$, $(f * f)(x) = 0$.
>
> For $x \in [0, 2]$, we distinguish two cases:
>
> - **Case 1:** $0 \le x \le 1$. The overlapping bounds for $t$ are $[0, x]$:
>
>   $$\begin{aligned}
>   (f * f)(x)
>   &= \int_0^x 1\,dt \\
>   &= x
>   \end{aligned}$$
>
> - **Case 2:** $1 \le x \le 2$. The overlapping bounds for $t$ are $[x - 1, 1]$:
>
>   $$\begin{aligned}
>   (f * f)(x)
>   &= \int_{x-1}^1 1\,dt \\
>   &= 1 - (x - 1) \\
>   &= 2 - x
>   \end{aligned}$$
>
> Combining the cases:
>
> $$(f * f)(x) = \begin{cases} x & \text{if } 0 \le x \le 1 \\ 2 - x & \text{if } 1 < x \le 2 \\ 0 & \text{otherwise} \end{cases}$$
>
> *Remark:* In probability theory, if $X_1, X_2 \sim \text{Uniform}(0, 1)$ independently, the probability density function of their sum $S = X_1 + X_2$ is the convolution of their individual densities, producing this symmetric triangular distribution on $[0, 2]$.

> **NOTE:**
>
> **Theorem 6 (Convolution of two uniform densities)** Let $f(x) = \mathbb{1}_{[0, 1]}(x)$ be the indicator of the unit interval. Then for every $x \in \mathbb{R}$,
>
> $$(f * f)(x) = \int_{-\infty}^\infty f(t)f(x - t)\,dt
> = \begin{cases}
> x & \text{if } 0 \le x \le 1 \\
> 2 - x & \text{if } 1 < x \le 2 \\
> 0 & \text{otherwise.}
> \end{cases}$$

> **NOTE:**
>
> *Proof*. This is the solution to [Exercise 11](#exr-miller-int-uniform-convolution), worked in [Solution 11](#sol-miller-int-uniform-convolution).
>
> The integrand $f(t)f(x - t)$ equals $1$ when both $t \in [0, 1]$ and $x - t \in [0, 1]$, and $0$ otherwise. The second condition is $x - 1 \le t \le x$, so the integrand is $1$ exactly on the overlap $[\max(0, x - 1), \min(1, x)]$, and the integral is the length of that overlap.
>
> - If $x < 0$ or $x > 2$, the overlap is empty, so $(f * f)(x) = 0$.
> - If $0 \le x \le 1$, the overlap is $[0, x]$, so $(f * f)(x) = \int_0^x 1\,dt = x$.
> - If $1 < x \le 2$, the overlap is $[x - 1, 1]$, so $(f * f)(x) = \int_{x-1}^1 1\,dt = 2 - x$.

# 7 The gamma function

> **NOTE:**
>
> **Definition 3 (Gamma function)** The **gamma function** $\Gamma$ is the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) defined for each $s > 0$ by:
>
> $$\Gamma(s) \stackrel{\text{def}}{=}\int_0^\infty u^{s - 1} \text{e}^{-u} \, du \tag{33}$$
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
> > [![The graph of the gamma function for s from 0.2 to 4.5. The curve starts high near s = 0.2, falls to a minimum of about 0.89 near s = 1.46, passes through the points (1, 1) and (2, 1), and then rises steeply, reaching 6 at s = 4.](calculus-ftc_files/figure-html/gamma-function-plot-1.png)](calculus-ftc_files/figure-html/gamma-function-plot-1.png "Figure 7: The graph of the gamma function \Gamma on [0.2, 4.5].")
> >
> > Figure 7: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [gamma function](#def-gamma-function) $\Gamma$ on $[0.2, 4.5]$.

> **NOTE:**
>
> **Example 11 (The gamma function at 1)** At $s = 1$, the [gamma function](#def-gamma-function) is $1$:
>
> $$\begin{aligned}
> \Gamma(1)
> &= \int_0^\infty u^{1 - 1} \text{e}^{-u} \, du
> && (\text{}\href{#eq-gamma-function}{\text{Equation~33}}\text{ at } s = 1) \\
> &= \int_0^\infty u^{0} \text{e}^{-u} \, du
> && (1 - 1 = 0) \\
> &= \int_0^\infty \text{e}^{-u} \, du
> && (u^{0} = 1) \\
> &= \lim_{b \to \infty} \int_0^b \text{e}^{-u} \, du
> && (\text{definition of an improper integral}) \\
> &= \lim_{b \to \infty} \mathopen{}\left[-\text{e}^{-u}\right]\mathclose{}_0^b
> && (\text{an antiderivative of } \text{e}^{-u} \text{ is } -\text{e}^{-u}) \\
> &= \lim_{b \to \infty} \mathopen{}\left(-\text{e}^{-b} + \text{e}^{0}\right)\mathclose{}
> && (\text{evaluating at the limits}) \\
> &= \lim_{b \to \infty} \mathopen{}\left(1 - \text{e}^{-b}\right)\mathclose{}
> && (\text{e}^{0} = 1) \\
> &= 1
> && (\text{e}^{-b} \to 0 \text{ as } b \to \infty)
> \end{aligned}
> \tag{34}$$
>
> [Figure 7](#fig-gamma-function) shows this value: the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $\Gamma$ passes through $(1, 1)$.

# Definitions on this page

- [Definition 1 (Accumulation function)](#def-accumulation-function)
- [Definition 2 (Evaluation bracket)](#def-evaluation-bracket)
- [Definition 3 (Gamma function)](#def-gamma-function)

Back to top

## References

\[1\]

W. Rudin, *Principles of mathematical analysis*, 3rd ed. in International series in pure and applied mathematics. New York: McGraw-Hill, 1976.

\[2\]

R. Larson and B. H. Edwards, *Calculus*, 11th ed. Boston, MA: Cengage Learning, 2018. Available: <https://www.cengage.com/c/calculus-11e-larson/>

\[3\]

A. D. Banner, *The calculus lifesaver : All the tools you need to excel at calculus*. in A princeton lifesaver study guide. Princeton, New Jersey: Princeton University Press, 2007. Available: <https://press.princeton.edu/books/paperback/9780691130880/the-calculus-lifesaver>

\[4\]

S. J. Miller, *The probability lifesaver: Calculus review problems*. 2016. Available: <https://web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/index.htm#:~:text=http%3A//web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/supplementalchap_calcreview.pdf>

\[5\]

Wikipedia contributors, “Even and odd functions — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Even_and_odd_functions>

\[6\]

D. G. Kleinbaum and M. Klein, *Survival analysis: A self-learning text*, 3rd ed. Springer, 2012. doi: [10.1007/978-1-4419-6646-9](https://doi.org/10.1007/978-1-4419-6646-9).
