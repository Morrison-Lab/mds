# Derivatives

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-01 19:04:41 (PST)

# 1 Limits and derivatives

> **NOTE:**
>
> **Definition 1 (Limit of a function at a point)**
>
> Let $f$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) defined at every point of an [open interval](https://morrison-lab.github.io/mcs/sets.html#def-open-interval) around $c$, except possibly at $c$ itself, and let $L$ be a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). The **limit** of $f(x)$ as $x$ approaches $c$ is $L$ [\[1\]](#ref-wikipedia_limit_of_a_function), written $\lim_{x \to c} f(x) = L$, if for every $\varepsilon> 0$ there is a $\delta> 0$ such that
>
> $$\mathopen{}\left|f(x) - L\right|\mathclose{} < \varepsilon\quad \text{for every } x \text{ with } 0 < \mathopen{}\left|x - c\right|\mathclose{} < \delta.$$
>
> Here $\mathopen{}\left|\cdot\right|\mathclose{}$ is the [absolute value](algebra-basics.llms.md#def-absolute-value). When such a real number $L$ exists, the limit **exists**; otherwise, the limit does not exist. The value $f(c)$, if it is defined, plays no role.

> **NOTE:**
>
> **Example 1 (The limit of** $3x + 1$ at $2$) $\lim_{x \to 2} (3x + 1) = 7$. Given $\varepsilon> 0$, take $\delta= \varepsilon/ 3$. For every $x$ with $0 < \mathopen{}\left|x - 2\right|\mathclose{} < \delta$, using the [distributive law](algebra-sums.llms.md#def-distributive) in the second line,
>
> $$\begin{aligned}
> \mathopen{}\left|(3x + 1) - 7\right|\mathclose{}
> &= \mathopen{}\left|3x - 6\right|\mathclose{}
> && \text{(subtract)}
> \\
> &= \mathopen{}\left|3(x - 2)\right|\mathclose{}
> && \text{(distributive law)}
> \\
> &= 3 \mathopen{}\left|x - 2\right|\mathclose{}
> && \text{(} \mathopen{}\left|3y\right|\mathclose{} = 3 \mathopen{}\left|y\right|\mathclose{} \text{, since } 3 > 0 \text{)}
> \\
> &< 3 \cdot\frac{\varepsilon}{3}
> && \text{(} \mathopen{}\left|x - 2\right|\mathclose{} < \delta= \varepsilon/ 3 \text{)}
> \\
> &= \varepsilon
> && \text{(multiply)}
> \end{aligned}$$
>
> For example, with $\varepsilon= 0.3$ and $\delta= 0.1$, the point $x = 2.05$ satisfies $0 < \mathopen{}\left|2.05 - 2\right|\mathclose{} < 0.1$, and
>
> $$\begin{aligned}
> \mathopen{}\left|(3 \cdot 2.05 + 1) - 7\right|\mathclose{} &= \mathopen{}\left|7.15 - 7\right|\mathclose{} \\
> &= 0.15 \\
> &< 0.3.
> \end{aligned}$$

> **NOTE:**
>
> **Definition 2 (Right-hand limit)** Let $f$ be a function and $L$ a real number. The **right-hand limit** of $f$ at $c$ is $L$ [\[2\]](#ref-wikipedia_one_sided_limit), written $\lim_{x \to c^+} f(x) = L$, if for every $\varepsilon> 0$ there is a $\delta> 0$ such that $\mathopen{}\left|f(x) - L\right|\mathclose{} < \varepsilon$ for every $x$ with $c < x < c + \delta$.

> **NOTE:**
>
> **Definition 3 (Left-hand limit)** Let $f$ be a function and $L$ a real number. The **left-hand limit** of $f$ at $c$ is $L$ [\[2\]](#ref-wikipedia_one_sided_limit), written $\lim_{x \to c^-} f(x) = L$, if for every $\varepsilon> 0$ there is a $\delta> 0$ such that $\mathopen{}\left|f(x) - L\right|\mathclose{} < \varepsilon$ for every $x$ with $c - \delta< x < c$.

> **NOTE:**
>
> **Definition 4 (One-sided limits)** Let $f$ be a function. The right-hand limit ([Definition 2](#def-right-hand-limit)) and the left-hand limit ([Definition 3](#def-left-hand-limit)) of $f$ at $c$ are the **one-sided limits** of $f$ at $c$.

> **NOTE:**
>
> **Example 2 (One-sided limits of a step function)** Let $H(x) = 1$ for $x \ge 0$ and $H(x) = 0$ for $x < 0$.
>
> - $\lim_{x \to 0^+} H(x) = 1$, because $H(x) = 1$ for every $x > 0$.
> - $\lim_{x \to 0^-} H(x) = 0$, because $H(x) = 0$ for every $x < 0$.
>
> The one-sided limits differ, since $1 \ne 0$, so $\lim_{x \to 0} H(x)$ does not exist.

> **NOTE:**
>
> *Remark 1* (A limit exists exactly when both one-sided limits exist and are equal). The limit $\lim_{x \to c} f(x)$ ([Definition 1](#def-limit)) exists exactly when both one-sided limits ([Definition 4](#def-one-sided-limit)) exist and are equal, and then all three are equal.

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist introduces limits and derivatives:
>
> - [Calculating Limits](https://www.youtube.com/watch?v=VUlOwf9P9Pc&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Exercises on Limits](https://www.youtube.com/watch?v=_2S3V5_DqAc&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Intro to Differential Calculus](https://www.youtube.com/watch?v=w1NJFmUEHWg&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [How Derivatives Arise from Limits](https://www.youtube.com/watch?v=9l0b37Kb030&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Derivative Notation](https://www.youtube.com/watch?v=457-HLoOo6U&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

> **NOTE:**
>
> **Definition 5 (Forward difference)**
>
> Let $f$ be a [real-valued function](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-vector-valued) of one variable whose [domain](https://morrison-lab.github.io/mcs/chapters/functions.html#def-domain) contains both $c$ and $c + h$. The **forward difference** of $f$ at $c$ with step $h$ is [\[3\]](#ref-wikipedia_finite_difference):
>
> $${{\Delta_{h}} f\mathopen{}\left(c\right)\mathclose{}} \stackrel{\text{def}}{=}f(c + h) - f(c)
> \tag{1}$$

> **NOTE:**
>
> **Example 3 (The forward difference of** $x^2$ at $1$)
>
> For $f(x) = x^2$, the [forward difference](#def-forward-difference) at $1$ with step $h$ is:
>
> $$\begin{aligned}
> {{\Delta_{h}} f\mathopen{}\left(1\right)\mathclose{}}
> &= f(1 + h) - f(1)
> && \text{(}\href{#def-forward-difference}{\text{Definition~5}}\text{)}
> \\
> &= (1 + h)^2 - 1^2
> && \text{(substitute into } f \text{)}
> \\
> &= 1 + 2h + h^2 - 1
> && \text{(expand } (1 + h)^2 \text{)}
> \\
> &= 2h + h^2
> && \text{(} 1 - 1 = 0 \text{)}
> \end{aligned}
> \tag{2}$$
>
> A step of $h = 0.5$ gives $2(0.5) + 0.5^2 = 1.25$, the height of the vertical segment in [Figure 1](#fig-forward-difference).
>
> Show code
>
> ``` downlit
> fwd_inputs <- seq(0.5, 2, by = 0.02)
> fwd_curve <- tibble::tibble(x = fwd_inputs, y = fwd_inputs^2) |>
>   labelled::set_variable_labels(x = "input, x", y = "output, f(x)")
> fwd_points <- tibble::tribble(
>   ~x, ~y, ~name,
>   1, 1, "(1, 1)",
>   1.5, 2.25, "(1.5, 2.25)"
> )
> fwd_pieces <- tibble::tribble(
>   ~x, ~y, ~xend, ~yend, ~piece,
>   1, 1, 1.5, 1, "step, 0.5",
>   1.5, 1, 1.5, 2.25, "forward difference, 1.25"
> )
> fwd_piece_aes <- ggplot2::aes(
>   x = x,
>   y = y,
>   xend = xend,
>   yend = yend,
>   color = piece,
>   linetype = piece
> )
>
> fwd_linetypes <- c("solid", "dotted")
>
> fwd_curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = y) +
>   ggplot2::geom_line(linewidth = 1) +
>   ggplot2::geom_abline(slope = 2.5, intercept = -1.5, linetype = "dashed") +
>   ggplot2::geom_segment(fwd_piece_aes, data = fwd_pieces, linewidth = 1.2) +
>   ggplot2::geom_point(data = fwd_points, size = 3) +
>   ggplot2::geom_text(
>     ggplot2::aes(label = name),
>     data = fwd_points,
>     hjust = 1.15,
>     vjust = -0.4
>   ) +
>   ggplot2::scale_linetype_manual(values = fwd_linetypes) +
>   ggplot2::labs(color = NULL, linetype = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![A rising curve with points at (1, 1) and (1.5, 2.25). A horizontal segment runs from the first point to x = 1.5, and a vertical segment runs from there up to the second point. A dashed straight line passes through both points.](calculus-derivatives_files/figure-html/fig-forward-difference-1.png)](calculus-derivatives_files/figure-html/fig-forward-difference-1.png "Figure 1: The forward difference of the square function at 1 with step 0.5. The dotted horizontal segment is the step, 0.5, and the thick vertical segment is the forward difference, 1.25. The dashed line through the two points has slope 1.25 / 0.5 = 2.5, the difference quotient.")
> >
> > Figure 1: The forward difference of the square function at 1 with step 0.5. The dotted horizontal segment is the step, 0.5, and the thick vertical segment is the forward difference, 1.25. The dashed line through the two points has slope 1.25 / 0.5 = 2.5, the difference quotient.

> **NOTE:**
>
> **Definition 6 (Forward-difference operator)**
>
> The **forward-difference operator** with step $h$ turns a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f$ into the function of its [forward differences](#def-forward-difference) [\[3\]](#ref-wikipedia_finite_difference):
>
> $$\mathopen{}\left({\Delta_{h}} f\right)\mathclose{}\mathopen{}\left(x\right)\mathclose{} \stackrel{\text{def}}{=}f(x + h) - f(x)
> \tag{3}$$

> **NOTE:**
>
> **Example 4 (The forward-difference operator applied to** $x^2$)
>
> For $f(x) = x^2$, the [forward-difference operator](#def-forward-difference-operator) gives:
>
> $$\begin{aligned}
> \mathopen{}\left({\Delta_{h}} f\right)\mathclose{}\mathopen{}\left(x\right)\mathclose{}
> &= (x + h)^2 - x^2
> && \text{(}\href{#def-forward-difference-operator}{\text{Definition~6}}\text{)}
> \\
> &= x^2 + 2hx + h^2 - x^2
> && \text{(expand } (x + h)^2 \text{)}
> \\
> &= 2hx + h^2
> && \text{(} x^2 - x^2 = 0 \text{)}
> \end{aligned}
> \tag{4}$$
>
> At $x = 1$ it is $2h + h^2$, the [forward difference](#def-forward-difference) of [Example 3](#exm-forward-difference). [Figure 2](#fig-forward-difference-operator) draws the whole function for $h = 0.5$.
>
> Show code
>
> ``` downlit
> operator_inputs <- seq(-2, 2, by = 0.1)
> operator_values <- tibble::tibble(x = operator_inputs) |>
>   dplyr::mutate(
>     `the function f` = x^2,
>     `its forward difference, step 0.5` = (x + 0.5)^2 - x^2
>   ) |>
>   tidyr::pivot_longer(-x, names_to = "curve", values_to = "output") |>
>   labelled::set_variable_labels(x = "input, x")
> operator_linetypes <- c("dashed", "solid")
>
> operator_values |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = output, color = curve, linetype = curve) +
>   ggplot2::geom_line(linewidth = 1) +
>   ggplot2::scale_linetype_manual(values = operator_linetypes) +
>   ggplot2::labs(color = NULL, linetype = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![A solid U-shaped curve with its lowest point at (0, 0), and a dashed straight line that rises from -1.75 at x = -2 to 2.25 at x = 2.](calculus-derivatives_files/figure-html/fig-forward-difference-operator-1.png)](calculus-derivatives_files/figure-html/fig-forward-difference-operator-1.png "Figure 2: The square function, and its forward difference with step 0.5. The operator turns the curve into the straight line x + 0.25. At x = 1 the line’s height is 1.25.")
> >
> > Figure 2: The square function, and its forward difference with step 0.5. The operator turns the curve into the straight line x + 0.25. At x = 1 the line’s height is 1.25.

> **NOTE:**
>
> **Definition 7 (Difference quotient (average rate of change))**
>
> Let $f$ be a [real-valued function](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-vector-valued) of one variable whose [domain](https://morrison-lab.github.io/mcs/chapters/functions.html#def-domain) contains both $c$ and $c + h$, with $h \ne 0$. The **difference quotient** of $f$ at $c$ with step $h$, also called the **average rate of change** of $f$ between $c$ and $c + h$, is the [forward difference](#def-forward-difference) divided by the step [\[4\]](#ref-wikipedia_difference_quotient):
>
> $$\frac{{{\Delta_{h}} f\mathopen{}\left(c\right)\mathclose{}}}{h} = {\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}}
> \tag{5}$$
>
> It is the [slope](algebra-polynomials.llms.md#def-slope) of the line through the [points](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(c, f(c))$ and $(c + h, f(c + h))$.

> **NOTE:**
>
> **Example 5 (The difference quotient of** $x^2$ at $1$)
>
> For $f(x) = x^2$ and $h \ne 0$, the [difference quotient](#def-difference-quotient) at $1$ is:
>
> $$\begin{aligned}
> \frac{{{\Delta_{h}} f\mathopen{}\left(1\right)\mathclose{}}}{h}
> &= \frac{2h + h^2}{h}
> && \text{(}\href{#eq-forward-difference-square}{\text{Equation~2}}\text{)}
> \\
> &= 2 + h
> && \text{(divide by } h \ne 0 \text{)}
> \end{aligned}
> \tag{6}$$
>
> It [tends to](#def-limit) $2$ as $h \to 0$. A step of $h = 0.5$ gives $2 + 0.5 = 2.5$, the [slope](algebra-polynomials.llms.md#def-slope) of the dashed line in [Figure 1](#fig-forward-difference).

> **NOTE:**
>
> **Example 6 (The growth of a pine tree)** The [`Loblolly`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/Loblolly.html) data in R give the heights of pine trees at six ages. Let $f(t)$ be the height in feet, at age $t$ years, of the tree grown from seed source 301. At age 3 its height was $f(3) = 4.51$, and at age 5 its height was $f(5) = 10.89$. The [difference quotient](#def-difference-quotient) at $c = 3$ with step $h = 2$ is
>
> $$\begin{aligned}
> {\frac{f\mathopen{}\left(3 + 2\right)\mathclose{} - f\mathopen{}\left(3\right)\mathclose{}}{2}}
> &= \frac{10.89 - 4.51}{2}
> && \text{(the data)}
> \\
> &= \frac{6.38}{2}
> && \text{(subtract)}
> \\
> &= 3.19.
> && \text{(divide)}
> \end{aligned}
> \tag{7}$$
>
> So the [average rate of change](#def-difference-quotient) of the height from age 3 to age 5 was 3.19 feet per year. [Figure 3](#fig-pine-growth) labels every step between neighboring ages with its difference quotient. The tree grew fastest from age 5 to age 10, and more slowly over each later step.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > pine <- datasets::Loblolly |>
> >   tibble::as_tibble() |>
> >   dplyr::filter(Seed == "301") |>
> >   dplyr::mutate(
> >     next_age = dplyr::lead(age),
> >     next_height = dplyr::lead(height),
> >     slope = (next_height - height) / (next_age - age)
> >   ) |>
> >   labelled::set_variable_labels(
> >     age = "Age (years), t",
> >     height = "Height (feet), f(t)"
> >   )
> > steps <- pine |>
> >   dplyr::filter(age < 25) |>
> >   dplyr::mutate(
> >     slope_text = sprintf("%.2f", slope),
> >     middle_age = (age + next_age) / 2,
> >     middle_height = (height + next_height) / 2
> >   )
> >
> > pine |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = age, y = height) +
> >   ggplot2::geom_line(colour = "#0072B2") +
> >   ggplot2::geom_point(size = 2) +
> >   ggplot2::geom_text(
> >     data = steps,
> >     ggplot2::aes(
> >       x = middle_age,
> >       y = middle_height,
> >       label = slope_text
> >     ),
> >     hjust = -0.3,
> >     vjust = 1.2
> >   ) +
> >   ggplot2::expand_limits(x = 0, y = 0)
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > # the tree from seed source 301 in R's Loblolly data
> > age = [3, 5, 10, 15, 20, 25]
> > height = [4.51, 10.89, 28.72, 41.74, 52.70, 60.92]
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > ax.plot(age, height, color="#0072B2")
> > ax.plot(age, height, "o", color="black")
> > for step in range(5):
> >     gain = height[step + 1] - height[step]
> >     slope = gain / (age[step + 1] - age[step])
> >     middle_age = (age[step] + age[step + 1]) / 2
> >     middle_height = (height[step] + height[step + 1]) / 2
> >     ax.annotate(
> >         f"{slope:.2f}",
> >         xy=(middle_age, middle_height),
> >         xytext=(8, -8),
> >         textcoords="offset points",
> >         verticalalignment="top",
> >     )
> > limits = ax.set_xlim(left=0)
> > limits = ax.set_ylim(bottom=0)
> > ax.set_xlabel("Age (years), t")
> > ax.set_ylabel("Height (feet), f(t)")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Six dots show a height that rises from about 5 feet at age 3 to about 61 feet at age 25. Five line segments join neighboring dots. Their labels, from left to right, are 3.19, 3.57, 2.60, 2.19 and 1.64.](calculus-derivatives_files/figure-html/pine-growth-r-1.png)](calculus-derivatives_files/figure-html/pine-growth-r-1.png "Figure 3: The height of a loblolly pine at six ages (dots). Each label is the difference quotient between two neighboring ages, in feet per year. It is the slope of the segment beside it.")
> >
> > ## Python
> >
> > [![Six dots show a height that rises from about 5 feet at age 3 to about 61 feet at age 25. Five line segments join neighboring dots. Their labels, from left to right, are 3.19, 3.57, 2.60, 2.19 and 1.64.](calculus-derivatives_files/figure-html/pine-growth-python-1.png)](calculus-derivatives_files/figure-html/pine-growth-python-1.png "Figure 3: The height of a loblolly pine at six ages (dots). Each label is the difference quotient between two neighboring ages, in feet per year. It is the slope of the segment beside it.")
> >
> > Figure 3: The height of a loblolly pine at six ages (dots). Each label is the [difference quotient](#def-difference-quotient) between two neighboring ages, in feet per year. It is the [slope](algebra-polynomials.llms.md#def-slope) of the segment beside it.

> **NOTE:**
>
> **Definition 8 (Differentiable function)**
>
> A function $f$ is **differentiable at** $x = c$ [\[5\]](#ref-wikipedia_differentiable_function) if the [limit](#def-limit) of the [difference quotient](#def-difference-quotient) as $h \to 0$,
>
> $$f'(c) \stackrel{\text{def}}{=}\lim_{h \to 0} {\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}} \tag{8}$$
>
> exists and is finite. The value of this limit is denoted $f'(c)$.
>
> [\[6, Sec. 2.1, p. 100\]](#ref-larsonCalc11e)

> **NOTE:**
>
> **Example 7 (A differentiable function, and a limit that is not finite)**
>
> - $f(x) = x^2$ is [differentiable at](#def-differentiable) $c = 3$. Simplify the [difference quotient](#def-difference-quotient):
>
>   $$\begin{aligned}
>   {\frac{f\mathopen{}\left(3 + h\right)\mathclose{} - f\mathopen{}\left(3\right)\mathclose{}}{h}}
>   &= \frac{(3 + h)^2 - 3^2}{h}
>   && \text{(substitute } f(x) = x^2 \text{)}
>   \\
>   &= \frac{9 + 6h + h^2 - 9}{h}
>   && \text{(expand } (3 + h)^2 \text{)}
>   \\
>   &= \frac{6h + h^2}{h}
>   && \text{(} 9 - 9 = 0 \text{)}
>   \\
>   &= 6 + h
>   && \text{(divide by } h \ne 0 \text{)}
>   \end{aligned}
>   \tag{9}$$
>
>   which tends to the finite limit $f'(3) = 6$ as $h \to 0$.
>
> - $g(x) = \sqrt[3]{x}$ is not differentiable at $c = 0$: the difference quotient
>
>   $$\begin{aligned}
>   \tfrac{g(h) - g(0)}{h} &= \tfrac{\sqrt[3]{h}}{h} \\
>   &= \tfrac{1}{(\sqrt[3]{h})^2}
>   \end{aligned}$$
>
>   grows without bound as $h \to 0$, so the limit is not finite.
>
> [Figure 4](#fig-differentiable-quotients) draws both difference quotients.
>
> Show code
>
> ``` downlit
> quotient_step_size <- 0.01
> quotient_steps <- seq(
>   from = quotient_step_size,
>   to = 1,
>   by = quotient_step_size
> )
> square_name <- "(a) Square function at 3"
> root_name <- "(b) Cube root function at 0"
> quotient_levels <- c(square_name, root_name)
> quotient_sides <- c(-1, 1)
> quotient_curves <- tidyr::expand_grid(
>   size = quotient_steps,
>   side = quotient_sides,
>   panel = quotient_levels
> ) |>
>   dplyr::mutate(
>     step = side * size,
>     quotient = dplyr::if_else(
>       condition = panel == square_name,
>       true = 6 + step,
>       false = size^(-2 / 3)
>     )
>   )
> quotient_gap <- tibble::tibble(
>   step = 0,
>   quotient = 6,
>   panel = square_name
> )
> step_label <- "Step, h"
> quotient_label <- "Difference quotient"
>
> quotient_curves |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = step,
>     y = quotient,
>     group = side
>   ) +
>   ggplot2::geom_line(linewidth = 1) +
>   ggplot2::geom_point(
>     data = quotient_gap,
>     mapping = ggplot2::aes(group = NULL),
>     shape = "circle filled",
>     fill = "white",
>     size = 3
>   ) +
>   ggplot2::facet_wrap("panel") +
>   ggplot2::expand_limits(y = 0) +
>   ggplot2::labs(
>     x = step_label,
>     y = quotient_label
>   )
> ```
>
> > **NOTE:**
> >
> > [![Two panels with the step from minus 1 to 1 on the horizontal axis. On the left, a straight line rises from 5 to 7, with an open circle at step 0 and height 6. On the right, two curves start at height 1 at steps minus 1 and 1 and rise steeply toward step 0, to a height of about 21.](calculus-derivatives_files/figure-html/fig-differentiable-quotients-1.png)](calculus-derivatives_files/figure-html/fig-differentiable-quotients-1.png "Figure 4: Two difference quotients as functions of the step. (a) The square function at 3, whose quotient approaches 6. (b) The cube root function at 0, whose quotient grows without bound. The open circle marks the height that the line in (a) approaches but does not reach at step 0, where the quotient is not defined.")
> >
> > Figure 4: Two [difference quotients](#def-difference-quotient) as functions of the step. (a) The square function at 3, whose quotient approaches 6. (b) The cube root function at 0, whose quotient grows without bound. The open circle marks the height that the line in (a) approaches but does not reach at step 0, where the quotient is not defined.

> **NOTE:**
>
> **Definition 9 (Derivative (rate of change))** If $f$ is differentiable at $c$ ([Definition 8](#def-differentiable)), the number $f'(c)$ is the **derivative** of $f$ at $c$ [\[7\]](#ref-wikipedia_derivative). It is also called the **rate of change**, or the **instantaneous rate of change**, of $f$ at $c$, since it is the [limit](#def-limit) of the [average rates of change](#def-difference-quotient) of $f$ over ever shorter [intervals](https://morrison-lab.github.io/mcs/chapters/sets.html#def-interval) with one [endpoint](https://morrison-lab.github.io/mcs/chapters/sets.html#def-interval) at $c$. The **derivative** of $f$ is the [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f'$ whose value at each $x$ where $f$ is [differentiable](#def-differentiable) is $f'(x)$.

> **NOTE:**
>
> **Definition 10 (Lagrange’s notation)** Writing the [derivative](#def-derivative) with a prime, as $f'$ or $f'(x)$, is **Lagrange’s notation** [\[8\]](#ref-wikipedia_notation_for_differentiation).

> **NOTE:**
>
> **Definition 11 (Leibniz notation)** Writing the [derivative](#def-derivative) of $f$ as $\frac{d f}{d x}$ or $\frac{d }{d x} f(x)$ is **Leibniz notation** [\[8\]](#ref-wikipedia_notation_for_differentiation).

> **NOTE:**
>
> **Example 8 (The derivative of** $x^2$)
>
> For $f(x) = x^2$, the computation in [Example 7](#exm-differentiable), with $3$ replaced by any [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $c$, gives ${\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}} = 2c + h$. The [limit](#def-limit) of $2c + h$ as $h \to 0$ is $2c$, so the [derivative](#def-derivative) of $f$ is $f'(x) = 2x$. For example, $f'(3) = 6$ and $f'(-1) = -2$, the [slopes](algebra-polynomials.llms.md#def-slope) of the two dashed lines in [Figure 5](#fig-derivative-square).
>
> Show code
>
> ``` downlit
> square_inputs <- seq(-2.5, 4, by = 0.02)
> square_curve <- tibble::tibble(x = square_inputs, y = square_inputs^2) |>
>   labelled::set_variable_labels(x = "input, x", y = "output, f(x)")
> square_points <- tibble::tribble(
>   ~x, ~name, ~side,
>   -1, "slope -2", 1.1,
>   3, "slope 6", -0.2
> ) |>
>   dplyr::mutate(y = x^2, slope = 2 * x, intercept = y - slope * x)
>
> square_curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = x, y = y) +
>   ggplot2::geom_line(linewidth = 1) +
>   ggplot2::geom_abline(
>     ggplot2::aes(slope = slope, intercept = intercept),
>     data = square_points,
>     linetype = "dashed"
>   ) +
>   ggplot2::geom_point(data = square_points, size = 3) +
>   ggplot2::geom_text(
>     ggplot2::aes(label = name, hjust = side),
>     data = square_points,
>     vjust = 1.8
>   )
> ```
>
> > **NOTE:**
> >
> > [![A U-shaped curve with its lowest point at (0, 0), and dots at (-1, 1) and (3, 9). A dashed line falls gently through the first dot, and another rises steeply through the second. Each touches the curve only at its dot.](calculus-derivatives_files/figure-html/fig-derivative-square-1.png)](calculus-derivatives_files/figure-html/fig-derivative-square-1.png "Figure 5: The square function and its slope at two points. Each dashed line touches the curve at a dot, and its slope is the derivative there: -2 at x = -1, and 6 at x = 3.")
> >
> > Figure 5: The square function and its slope at two points. Each dashed line touches the curve at a dot, and its slope is the derivative there: -2 at x = -1, and 6 at x = 3.

> **NOTE:**
>
> **Example 9 (A computed difference quotient of** $x^2$) The [difference quotient](#def-difference-quotient) of $f(x) = x^2$ at $3$ is $6 + h$ ([Equation 9](#eq-differentiable-square-at-3)), and the [derivative](#def-derivative) there is $6$ ([Example 8](#exm-derivative)). So in exact arithmetic the [error](https://en.wikipedia.org/wiki/Approximation_error) of the difference quotient is the size of the step:
>
> $$\mathopen{}\left|(6 + h) - 6\right|\mathclose{} = \mathopen{}\left|h\right|\mathclose{}
> \tag{10}$$
>
> A computer keeps only about 16 digits of a number. When $h$ is small, $(3 + h)^2$ and $9$ share most of those digits, and few correct digits remain after the subtraction [\[9\]](#ref-wikipedia_numerical_differentiation). [Figure 6](#fig-derivative-by-computer) shows the computed error at steps from $1$ to $10^{-16}$. It shrinks with $h$ until $h = 10^{-8}$. At every smaller step it is larger than that smallest error. At $h = 10^{-16}$ the computer rounds $3 + h$ to $3$, and the computed [quotient](algebra-sums.llms.md#def-quotient) is $0$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > power <- 0:16
> > quotients <- tibble::tibble(step = 10^(-power)) |>
> >   dplyr::mutate(
> >     quotient = ((3 + step)^2 - 3^2) / step,
> >     error = abs(quotient - 6)
> >   ) |>
> >   labelled::set_variable_labels(
> >     step = "Step, h",
> >     error = "Error of the difference quotient"
> >   )
> >
> > quotients |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = step,
> >     y = error
> >   ) +
> >   ggplot2::geom_abline(linetype = "dashed") +
> >   ggplot2::geom_point(
> >     colour = "#0072B2",
> >     size = 2
> >   ) +
> >   ggplot2::scale_x_log10() +
> >   ggplot2::scale_y_log10()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > steps = [10.0**-power for power in range(17)]
> > quotients = [((3 + step) ** 2 - 3**2) / step for step in steps]
> > errors = [abs(quotient - 6) for quotient in quotients]
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > ax.loglog(steps, steps, "--", color="black")
> > ax.loglog(steps, errors, "o", color="#0072B2")
> > ax.set_xlabel("Step, h")
> > ax.set_ylabel("Error of the difference quotient")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Seventeen dots on axes that both use powers of ten. From step 1 down to step 10 to the minus 7 the dots lie on a dashed line along which the error equals the step. At smaller steps they leave the line and rise to an error of 6 at step 10 to the minus 16.](calculus-derivatives_files/figure-html/derivative-by-computer-r-1.png)](calculus-derivatives_files/figure-html/derivative-by-computer-r-1.png "Figure 6: The error of the computed difference quotient of x^2 at 3, for steps h from 1 down to 10^{-16} (dots). The dashed line is the error \mathopen{}\left|h\right|\mathclose{} of exact arithmetic. Both axes are on a log scale, so that every step has its own dot.")
> >
> > ## Python
> >
> > [![Seventeen dots on axes that both use powers of ten. From step 1 down to step 10 to the minus 7 the dots lie on a dashed line along which the error equals the step. At smaller steps they leave the line and rise to an error of 6 at step 10 to the minus 16.](calculus-derivatives_files/figure-html/derivative-by-computer-python-1.png)](calculus-derivatives_files/figure-html/derivative-by-computer-python-1.png "Figure 6: The error of the computed difference quotient of x^2 at 3, for steps h from 1 down to 10^{-16} (dots). The dashed line is the error \mathopen{}\left|h\right|\mathclose{} of exact arithmetic. Both axes are on a log scale, so that every step has its own dot.")
> >
> > Figure 6: The [error](https://en.wikipedia.org/wiki/Approximation_error) of the computed [difference quotient](#def-difference-quotient) of $x^2$ at $3$, for steps $h$ from $1$ down to $10^{-16}$ (dots). The dashed line is the error $\mathopen{}\left|h\right|\mathclose{}$ of exact arithmetic. Both axes are on a log scale, so that every step has its own dot.

> **NOTE:**
>
> **Definition 12 (Right-hand derivative)**
>
> Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) values, defined at $c$. The **right-hand derivative** of $f$ at $c$, denoted $f'_+(c)$, is the [right-hand limit](#def-right-hand-limit) of the [difference quotient](#def-difference-quotient) at step $0$ [\[10\]](#ref-wikipedia_semi_differentiability), [\[11\]](#ref-wiktionary_right-hand), [\[12\]](#ref-wiktionary_derivative):
>
> $$f'_+(c) \stackrel{\text{def}}{=}\lim_{h \to 0^+} {\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}}
> \tag{11}$$
>
> The right-hand derivative $f'_+(c)$ [exists](#def-limit) when the right-hand limit does.

> **NOTE:**
>
> **Definition 13 (Left-hand derivative)**
>
> Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) values, defined at $c$. The **left-hand derivative** of $f$ at $c$, denoted $f'_-(c)$, is the [left-hand limit](#def-left-hand-limit) of the [difference quotient](#def-difference-quotient) at step $0$ [\[10\]](#ref-wikipedia_semi_differentiability), [\[12\]](#ref-wiktionary_derivative), [\[13\]](#ref-wiktionary_left-hand):
>
> $$f'_-(c) \stackrel{\text{def}}{=}\lim_{h \to 0^-} {\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}}
> \tag{12}$$
>
> The left-hand derivative $f'_-(c)$ [exists](#def-limit) when the left-hand limit does.

> **NOTE:**
>
> **Definition 14 (One-sided derivatives)**
>
> The [right-hand derivative](#def-right-hand-derivative) and the [left-hand derivative](#def-left-hand-derivative) of $f$ at $c$ are the **one-sided derivatives** of $f$ at $c$ [\[10\]](#ref-wikipedia_semi_differentiability).

> **NOTE:**
>
> **Example 10 (One-sided derivatives of** $\mathopen{}\left|x\right|\mathclose{}$ at $0$) Let $f(x) = \mathopen{}\left|x\right|\mathclose{}$, the [absolute value](algebra-basics.llms.md#def-absolute-value), and $c = 0$.
>
> - For $h > 0$, $\mathopen{}\left|h\right|\mathclose{} = h$, so
>
>   $$\begin{aligned}
>   {\frac{f\mathopen{}\left(0 + h\right)\mathclose{} - f\mathopen{}\left(0\right)\mathclose{}}{h}} &= \frac{h - 0}{h} \\
>   &= 1.
>   \end{aligned}
>   \tag{13}$$
>
>   The right-hand derivative of $f$ at $0$ is $1$.
>
> - For $h < 0$, $\mathopen{}\left|h\right|\mathclose{} = -h$, so
>
>   $$\begin{aligned}
>   {\frac{f\mathopen{}\left(0 + h\right)\mathclose{} - f\mathopen{}\left(0\right)\mathclose{}}{h}} &= \frac{-h - 0}{h} \\
>   &= -1.
>   \end{aligned}
>   \tag{14}$$
>
>   The left-hand derivative of $f$ at $0$ is $-1$.
>
> For example, $h = 0.5$ gives $\tfrac{0.5}{0.5} = 1$, and $h = -0.5$ gives $\tfrac{0.5}{-0.5} = -1$. The one-sided derivatives differ, since $1 \ne -1$. In [Figure 7](#fig-one-sided-quotient), the two pieces approach different heights.
>
> Show code
>
> ``` downlit
> abs_pieces <- tibble::tribble(
>   ~far_step, ~quotient,
>   -1, -1,
>   1, 1
> )
> abs_step_label <- "Step, h"
> abs_quotient_label <- "Difference quotient"
>
> abs_pieces |>
>   ggplot2::ggplot() +
>   ggplot2::aes(y = quotient) +
>   ggplot2::geom_segment(
>     mapping = ggplot2::aes(
>       x = far_step,
>       xend = 0,
>       yend = quotient
>     ),
>     linewidth = 1
>   ) +
>   ggplot2::geom_point(
>     mapping = ggplot2::aes(x = 0),
>     shape = "circle filled",
>     fill = "white",
>     size = 3
>   ) +
>   ggplot2::labs(
>     x = abs_step_label,
>     y = abs_quotient_label
>   )
> ```
>
> > **NOTE:**
> >
> > [![Two horizontal line segments. The left one runs from step minus 1 to step 0 at height minus 1, and the right one runs from step 0 to step 1 at height 1. Each ends in an open circle at step 0.](calculus-derivatives_files/figure-html/fig-one-sided-quotient-3.png)](calculus-derivatives_files/figure-html/fig-one-sided-quotient-3.png "Figure 7: The difference quotient of the absolute value at 0, as a function of the step. It is 1 for every positive step and -1 for every negative step. The open circles show that it has no value at step 0.")
> >
> > Figure 7: The [difference quotient](#def-difference-quotient) of the [absolute value](algebra-basics.llms.md#def-absolute-value) at 0, as a function of the step. It is 1 for every positive step and -1 for every negative step. The open circles show that it has no value at step 0.

> **NOTE:**
>
> **Definition 15 (Second derivative)** Let $f$ be a real-valued function of one variable whose derivative $f'$ ([Definition 9](#def-derivative)) exists at every point of an [open interval](https://morrison-lab.github.io/mcs/sets.html#def-open-interval) containing $c$. If $f'$ is differentiable ([Definition 8](#def-differentiable)) at $c$, its derivative there, written $f''(c)$ or $\frac{d ^2 f}{d x^2}$, is the **second derivative** of $f$ at $c$ [\[14\]](#ref-wikipedia_second_derivative).

> **NOTE:**
>
> **Example 11 (The second derivative of** $x^3$) For $f(x) = x^3$, the power rule ([Theorem 3](#thm-deriv-polynomial)) gives $f'(x) = 3x^2$ at every $x$, and differentiating again, with the constant multiple rule ([Theorem 2](#thm-deriv-const-factor)), gives
>
> $$\begin{aligned}
> f''(x) &= 3 \cdot 2x \\
> &= 6x.
> \end{aligned}$$
>
> So $f''(2) = 12$, $f''(0) = 0$, and $f''(-1) = -6$.

> **NOTE:**
>
> **Definition 16 (Smooth function (infinitely differentiable function))** A [real-valued function](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-vector-valued) $f$ of one variable is **smooth** on an [open interval](https://morrison-lab.github.io/mcs/sets.html#def-open-interval) $I$, also called **infinitely differentiable** on $I$, if it has a [derivative](#def-derivative) of every order at every [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) of $I$: the first derivative $f'$ [exists](#def-limit) on $I$, so does the [second derivative](#def-second-derivative) $f''$, and so on, each derivative being [differentiable at](#def-differentiable) every point of $I$ [\[15\]](#ref-wikipedia_smoothness).

> **NOTE:**
>
> **Example 12 (A smooth function and one that is not)** $f(x) = x^3$ is smooth on $\mathbb{R}$. By the [power rule](#thm-deriv-polynomial), later on this page, its [derivatives](#def-derivative) are $f'(x) = 3x^2$, $f''(x) = 6x$, $f'''(x) = 6$, and $0$ from then on, and each of them is [differentiable at](#def-differentiable) every $x$.
>
> $g(x) = x \mathopen{}\left|x\right|\mathclose{}$ is not smooth on any [open interval](https://morrison-lab.github.io/mcs/sets.html#def-open-interval) containing $0$. Its derivative is $g'(x) = 2 \mathopen{}\left|x\right|\mathclose{}$ at every $x$, and $2 \mathopen{}\left|x\right|\mathclose{}$ is not differentiable at $0$, so $g''(0)$ does not exist. [Figure 8](#fig-smooth-function) shows $g$ and $g'$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > sm_x_sm <- seq(-1, 1, length.out = 201)
> > sm_labels_sm <- c("g(x) = x|x|", "g'(x) = 2|x|")
> > sm_values_sm <- c(sm_x_sm * abs(sm_x_sm), 2 * abs(sm_x_sm))
> > sm_n_sm <- length(sm_x_sm)
> > sm_fn_sm <- rep(sm_labels_sm, each = sm_n_sm)
> > sm_fn_sm <- factor(sm_fn_sm, levels = sm_labels_sm)
> > sm_x_rep_sm <- rep(sm_x_sm, 2)
> > sm_curves_sm <- tibble::tibble(
> >   x = sm_x_rep_sm, value = sm_values_sm, fn = sm_fn_sm
> > )
> > sm_origin_fn_sm <- factor(sm_labels_sm, levels = sm_labels_sm)
> > sm_origin_sm <- tibble::tibble(x = 0, value = 0, fn = sm_origin_fn_sm)
> > sm_aes_sm <- ggplot2::aes(x = x, y = value)
> > sm_facet_sm <- ggplot2::vars(fn)
> > sm_curves_sm |>
> >   ggplot2::ggplot() +
> >   sm_aes_sm +
> >   ggplot2::geom_line(colour = "#0072B2") +
> >   ggplot2::geom_point(data = sm_origin_sm, colour = "#D55E00", size = 3) +
> >   ggplot2::facet_wrap(sm_facet_sm, scales = "free_y") +
> >   ggplot2::labs(x = "x", y = "function value")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > sm_x_py = np.linspace(-1, 1, 201)
> > fig, axes = plt.subplots(1, 2, figsize=(6, 3), layout="constrained")
> > axes[0].plot(sm_x_py, sm_x_py * np.abs(sm_x_py), color="#0072B2")
> > axes[0].plot([0], [0], "o", color="#D55E00")
> > axes[0].set_title("g(x) = x|x|")
> > axes[1].plot(sm_x_py, 2 * np.abs(sm_x_py), color="#0072B2")
> > axes[1].plot([0], [0], "o", color="#D55E00")
> > axes[1].set_title("g'(x) = 2|x|")
> > for ax in axes:
> >     ax.set_xlabel("x")
> > plt.show();
> > ```
> >
> > ## R
> >
> > [![Two side-by-side plots on x from -1 to 1, each with a vermilion circle at the origin. The first, g of x equals x times the absolute value of x, is a blue curve that looks smooth, falling below zero to the left of the origin and rising above it to the right. The second, its derivative 2 times the absolute value of x, is a blue V shape with a sharp corner at the origin.](calculus-derivatives_files/figure-html/smooth-function-r-1.png)](calculus-derivatives_files/figure-html/smooth-function-r-1.png "Figure 8: The function g(x) = x \mathopen{}\left|x\right|\mathclose{} of Example 12 looks smooth, but its derivative 2 \mathopen{}\left|x\right|\mathclose{} has a corner at 0, where it has no derivative.")
> >
> > ## Python
> >
> > [![Two side-by-side plots on x from -1 to 1, each with a vermilion circle at the origin. The first, g of x equals x times the absolute value of x, is a blue curve that looks smooth, falling below zero to the left of the origin and rising above it to the right. The second, its derivative 2 times the absolute value of x, is a blue V shape with a sharp corner at the origin.](calculus-derivatives_files/figure-html/smooth-function-python-1.png)](calculus-derivatives_files/figure-html/smooth-function-python-1.png "Figure 8: The function g(x) = x \mathopen{}\left|x\right|\mathclose{} of Example 12 looks smooth, but its derivative 2 \mathopen{}\left|x\right|\mathclose{} has a corner at 0, where it has no derivative.")
> >
> > Figure 8: The function $g(x) = x \mathopen{}\left|x\right|\mathclose{}$ of [Example 12](#exm-smooth-function) looks smooth, but its [derivative](#def-derivative) $2 \mathopen{}\left|x\right|\mathclose{}$ has a corner at $0$, where it has no derivative.

> **NOTE:**
>
> *Remark 2* (“Smooth” in statistics and machine learning). Statistics and machine learning texts often use “smooth” loosely, for a function with as many [derivatives](#def-derivative) as the reasoning at hand needs, usually two. For example, a [cubic](algebra-polynomials.llms.md#def-cubic-polynomial) spline, a curve made of [polynomial](algebra-polynomials.llms.md#def-polynomial) pieces of [degree](algebra-polynomials.llms.md#def-polynomial-degree) $3$ that meet at knots with matching first and [second derivatives](#def-second-derivative), is called smooth, although its third derivative jumps at each knot, so it is not smooth in the sense of [Definition 16](#def-smooth-function). When a claim depends on the number of derivatives, name that number (“twice-differentiable”) rather than saying “smooth”.

# 2 Derivative rules

> **NOTE:**
>
> **Theorem 1 (Constant rule)** If $c$ is [constant with respect to](https://morrison-lab.github.io/vcods/vector-calculus-derivative-rules.html#def-constant-wrt-vector) $x$, then
>
> $$\frac{\partial}{\partial x}c = 0$$

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has a video on this rule:
>
> - [The Derivative of a Constant](https://www.youtube.com/watch?v=GL5Rqgn7i9g&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

> **NOTE:**
>
> **Theorem 2 (Constant multiple rule)** If $a$ is [constant with respect to](https://morrison-lab.github.io/vcods/vector-calculus-derivative-rules.html#def-constant-wrt-vector) $x$ and $y$ is a [differentiable function](#def-differentiable) of $x$, then: $$\frac{\partial}{\partial x}ay = a \frac{\partial y}{\partial x}$$

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has a video on this rule:
>
> - [The Constant Multiple Rule for Derivatives](https://www.youtube.com/watch?v=zgNEiW0JHQA&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

> **NOTE:**
>
> **Theorem 3 (Power rule)** For every [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $q$ and every $x > 0$ [\[16\]](#ref-wikipedia_power_rule), the [derivative](#def-derivative) of the [power](algebra-exponentials.llms.md#def-real-power) $x^q$ is:
>
> $$\frac{\partial}{\partial x}x^q = qx^{q-1}$$
>
> When $q$ is a [positive integer](https://morrison-lab.github.io/mcs/number-systems.html#def-positive-integer), the same [formula](https://morrison-lab.github.io/mcs/expressions-algorithms.html#def-closed-form-expression) holds for every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$.

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has videos on this rule, on the sum rule (the derivative of a sum is the sum of the derivatives), and on exercises that combine the rules so far:
>
> - [The Power Rule for Derivatives](https://www.youtube.com/watch?v=pyB2Rpcs6LQ&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [The Sum Rule for Derivatives](https://www.youtube.com/watch?v=WgjuA94Dj54&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Exercises on Derivative Rules](https://www.youtube.com/watch?v=EANCBJiw9pE&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

> **NOTE:**
>
> **Exercise 1 (Derivative of polynomial and power functions)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.1.
>
> Find the derivative of
>
> $$f(x) = 4x^5 + 3x^2 + x^{1/3}$$

> **NOTE:**
>
> *Solution 1*. Differentiate term by term using the constant multiple rule ([Theorem 2](#thm-deriv-const-factor)) and the power rule ([Theorem 3](#thm-deriv-polynomial)):
>
> $$\begin{aligned}
> \frac{d }{d x}(4x^5) &= 4 \cdot(5x^4) \\
> &= 20x^4
> \\
> \frac{d }{d x}(3x^2) &= 3 \cdot(2x) \\
> &= 6x
> \\
> \frac{d }{d x}(x^{1/3}) &= \frac{1}{3}x^{1/3 - 1} \\
> &= \frac{1}{3}x^{-2/3}
> \end{aligned}$$
>
> Combining the three terms yields:
>
> $$f'(x) = 20x^4 + 6x + \frac{1}{3}x^{-2/3}$$

> **NOTE:**
>
> **Exercise 2 (Finding points with a prescribed slope)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.14.
>
> Let $f(x) = \frac{1}{3}x^3 + x^2 - x - 1$. Find all points on the graph of $f$ where the slope is:
>
> 1.  $-1$
> 2.  $2$
> 3.  $0$

> **NOTE:**
>
> *Solution 2*. The slope is given by the derivative:
>
> $$f'(x) = x^2 + 2x - 1$$
>
> **1. Slope** $-1$: Solve
>
> $$\begin{aligned}
> x^2 + 2x - 1 = -1 &\iff x^2 + 2x = 0 \\
> &\iff x(x + 2) = 0.
> \end{aligned}$$
>
> The roots are $x = 0$ and $x = -2$. Evaluating $f$: $f(0) = -1$ and
>
> $$\begin{aligned}
> f(-2) &= -\frac{8}{3} + 4 + 2 - 1 \\
> &= \frac{7}{3}.
> \end{aligned}$$
>
> The points are $(0, -1)$ and $(-2, 7/3)$.
>
> **2. Slope** $2$: Solve
>
> $$\begin{aligned}
> x^2 + 2x - 1 = 2 &\iff x^2 + 2x - 3 = 0 \\
> &\iff (x + 3)(x - 1) = 0.
> \end{aligned}$$
>
> The roots are $x = -3$ and $x = 1$. Evaluating $f$:
>
> $$\begin{aligned}
> f(-3) &= -9 + 9 + 3 - 1 \\
> &= 2
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> f(1) &= \frac{1}{3} + 1 - 1 - 1 \\
> &= -\frac{2}{3}.
> \end{aligned}$$
>
> The points are $(-3, 2)$ and $(1, -2/3)$.
>
> **3. Slope** $0$: Solve $x^2 + 2x - 1 = 0$. By the quadratic formula:
>
> $$\begin{aligned}
> x
> &= \frac{-2 \pm \sqrt{4 - 4(1)(-1)}}{2} \\
> &= \frac{-2 \pm \sqrt{8}}{2} \\
> &= -1 \pm \sqrt{2}
> \end{aligned}$$

> **NOTE:**
>
> **Theorem 4 (Derivative of natural logarithm)** For every $x > 0$, the [derivative](#def-derivative) of the [natural logarithm](algebra-exponentials.llms.md#def-natural-log) is:
>
> $$\begin{aligned}
> {\operatorname{log}'\mathopen{}\left\{x\right\}\mathclose{}}
> &= \frac{1}{x} \\
> &= x^{-1}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 3 (Derivative after logarithmic simplification)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.4.
>
> Find the derivative of
>
> $$f(x) = \log(4x) - \log(2x)$$
>
> for $x > 0$.

> **NOTE:**
>
> *Solution 3*. Simplify before differentiating using the quotient property of logarithms:
>
> $$\begin{aligned}
> f(x)
> &= \log(4x) - \log(2x) \\
> &= \log\mathopen{}\left(\frac{4x}{2x}\right)\mathclose{} \\
> &= \log 2
> \end{aligned}$$
>
> Because $\log 2$ is constant with respect to $x$, the constant rule ([Theorem 1](#thm-deriv-const)) gives:
>
> $$f'(x) = 0$$
>
> *Remark:* While one could apply the chain rule separately to each term, giving
>
> $$\begin{aligned}
> \frac{4}{4x} - \frac{2}{2x} &= \frac{1}{x} - \frac{1}{x} \\
> &= 0,
> \end{aligned}$$
>
> simplifying algebraically first is faster and prevents arithmetic errors.

> **NOTE:**
>
> **Theorem 5 (Derivative of exponential)** For every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$, the [derivative](#def-derivative) of the [exponential function](algebra-exponentials.llms.md#def-exponential-function) is:
>
> $${\operatorname{exp}'\mathopen{}\left\{x\right\}\mathclose{}} = {\operatorname{exp}\mathopen{}\left\{x\right\}\mathclose{}}$$

> **NOTE:**
>
> **Theorem 6 (Derivative of sine)** For every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$, the [derivative](#def-derivative) of the [sine](algebra-trigonometry.llms.md#def-sine) [function](https://morrison-lab.github.io/mcs/functions.html#def-function) is:
>
> $$\frac{\partial}{\partial x}\sin x = \cos x$$

> **NOTE:**
>
> **Theorem 7 (Derivative of cosine)** For every [real](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $x$, the [derivative](#def-derivative) of the [cosine](algebra-trigonometry.llms.md#def-cosine-sine) [function](https://morrison-lab.github.io/mcs/functions.html#def-function) is:
>
> $$\frac{\partial}{\partial x}\cos x = -\sin x$$

> **NOTE:**
>
> **Theorem 8 (Product rule)** If $a$ and $b$ are [differentiable functions](#def-differentiable) of $x$ [\[18\]](#ref-wikipedia_product_rule), then
>
> $$(ab)' = ab' + ba'$$

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has a video on this rule:
>
> - [The Product Rule for Derivatives](https://www.youtube.com/watch?v=-YFKJRp9Ncc&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

> **NOTE:**
>
> **Exercise 4 (Derivative of a product)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.2.
>
> Find the derivative of
>
> $$f(x) = (x^4 + 3x^2 + 8)\cos x$$

> **NOTE:**
>
> *Solution 4*. Apply the product rule ([Theorem 8](#thm-product-rule)) with:
>
> $$u(x) = x^4 + 3x^2 + 8, \qquad v(x) = \cos x$$
>
> Their derivatives are:
>
> $$u'(x) = 4x^3 + 6x, \qquad v'(x) = -\sin x$$
>
> By the product rule:
>
> $$\begin{aligned}
> f'(x) &= u'(x)v(x) + u(x)v'(x)
> \\
> &= (4x^3 + 6x)\cos x - (x^4 + 3x^2 + 8)\sin x
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 5 (Second derivative of a product)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.15.
>
> Find the second derivative of
>
> $$f(x) = (x^4 + 3x^2 + 8)\cos x$$

> **NOTE:**
>
> *Solution 5*. From [Exercise 4](#exr-miller-deriv-product-poly-cos), the first derivative is:
>
> $$f'(x) = (4x^3 + 6x)\cos x - (x^4 + 3x^2 + 8)\sin x$$
>
> Differentiate each term via the product rule:
>
> $$\begin{aligned}
> \frac{d }{d x}\mathopen{}\left[(4x^3 + 6x)\cos x\right]\mathclose{} &= (12x^2 + 6)\cos x - (4x^3 + 6x)\sin x
> \\
> \frac{d }{d x}\mathopen{}\left[-(x^4 + 3x^2 + 8)\sin x\right]\mathclose{} &= -(4x^3 + 6x)\sin x - (x^4 + 3x^2 + 8)\cos x
> \end{aligned}$$
>
> Combining and grouping like trigonometric terms:
>
> $$\begin{aligned}
> f''(x) &= \mathopen{}\left[(12x^2 + 6) - (x^4 + 3x^2 + 8)\right]\mathclose{}\cos x - 2(4x^3 + 6x)\sin x
> \\
> &= (-x^4 + 9x^2 - 2)\cos x - (8x^3 + 12x)\sin x
> \end{aligned}$$

> **NOTE:**
>
> **Theorem 9 (Quotient rule)** If $a$ and $b$ are [differentiable functions](#def-differentiable) of $x$ [\[19\]](#ref-wikipedia_quotient_rule) and $b \neq 0$, then
>
> $$(a/b)' = a'/b - (a/b^2)b'$$

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has a video on this rule:
>
> - [The Quotient Rule for Derivatives](https://www.youtube.com/watch?v=apqvDKiWMsQ&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

> **NOTE:**
>
> **Exercise 6 (Derivative of a rational function)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.12.
>
> Find the derivative of
>
> $$f(x) = \frac{x^2 - 1}{x - 1}$$
>
> for $x \ne 1$.

> **NOTE:**
>
> *Solution 6*. Factor the numerator before differentiating:
>
> $$\begin{aligned}
> f(x)
> &= \frac{(x - 1)(x + 1)}{x - 1} \\
> &= x + 1 \qquad (x \ne 1)
> \end{aligned}$$
>
> Differentiating directly gives $f'(x) = 1$.
>
> *Alternative (quotient rule):* Using [Theorem 9](#thm-quotient-rule) with $u(x) = x^2 - 1$ and $v(x) = x - 1$:
>
> $$\begin{aligned}
> f'(x)
> &= \frac{2x(x - 1) - (x^2 - 1)(1)}{(x - 1)^2} \\
> &= \frac{x^2 - 2x + 1}{(x - 1)^2} \\
> &= \frac{(x - 1)^2}{(x - 1)^2} \\
> &= 1
> \end{aligned}$$
>
> Both methods yield $1$, but factoring first eliminates tedious algebraic simplification.

> **NOTE:**
>
> **Theorem 10 (Chain rule)** If $a$ is a [differentiable function](#def-differentiable) of $b$ [\[20\]](#ref-wikipedia_chain_rule), and $b$ is a differentiable function of $c$, then $a$ is a differentiable function of $c$, and
>
> $$\begin{aligned}
> \frac{d a}{d c} &=
> \frac{d a}{d b} \frac{d b}{d c}
> \\
> &= \frac{d b}{d c} \frac{d a}{d b}
> \end{aligned}$$
>
> or in Lagrange’s notation ([Definition 9](#def-derivative)), if $g$ is [differentiable at](#def-differentiable) $x$ and $f$ is differentiable at $g(x)$, then for the [composition](https://morrison-lab.github.io/mcs/functions.html#def-composition) $f \circ g$, with [inner function](https://morrison-lab.github.io/mcs/functions.html#def-inner-function) $g$ and [outer function](https://morrison-lab.github.io/mcs/functions.html#def-outer-function) $f$:
>
> $$(f(g(x)))' = g'(x) f'(g(x))$$

> **NOTE:**
>
> **Example 13 (The chain rule for three functions)** Adapted from the calculus page of the [ML Glossary](https://ml-cheatsheet.readthedocs.io/en/latest/calculus.html).
>
> To find the [derivative](#def-derivative) of $y = {\sin\mathopen{}\left((4x)^2\right)\mathclose{}}$, name the value after each step:
>
> - $u = 4x$
> - $v = u^2$
> - $y = {\sin\mathopen{}\left(v\right)\mathclose{}}$
>
> [Figure 9](#fig-chain-rule-three) draws the three [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) in order, with the derivative of each above its arrow. Use the [chain rule](#thm-chain-rule) twice:
>
> $$\begin{aligned}
> \frac{d y}{d x}
> &= \frac{d y}{d v} \frac{d v}{d x}
> && \text{(outer: sine)}
> \\
> &= \frac{d y}{d v} \frac{d v}{d u} \frac{d u}{d x}
> && \text{(outer: square)}
> \\
> &= {\cos\mathopen{}\left(v\right)\mathclose{}} \cdot 2u \cdot 4
> && \text{(derivatives)}
> \\
> &= {\cos\mathopen{}\left((4x)^2\right)\mathclose{}} \cdot 2(4x) \cdot 4
> && \text{(substitute)}
> \\
> &= 32x {\cos\mathopen{}\left(16x^2\right)\mathclose{}}
> && \text{(multiply)}
> \end{aligned}
> \tag{15}$$
>
> Show code
>
> ``` downlit
> chain_values <- tibble::tribble(
>   ~place, ~value,
>   1, "x",
>   2, "u",
>   3, "v",
>   4, "y"
> )
> chain_arrows <- tibble::tribble(
>   ~start, ~rule, ~derivative,
>   1, "u == 4*x", "du/dx == 4",
>   2, "v == u^2", "dv/du == 2*u",
>   3, "y == sin(v)", "dy/dv == cos(v)"
> ) |>
>   dplyr::mutate(
>     from = start + 0.15,
>     to = start + 0.85,
>     middle = start + 0.5
>   )
> chain_arrow_length <- grid::unit(0.1, "inches")
> chain_arrow_head <- ggplot2::arrow(length = chain_arrow_length)
>
> chain_arrows |>
>   ggplot2::ggplot() +
>   ggplot2::geom_segment(
>     ggplot2::aes(
>       x = from,
>       xend = to,
>       y = 0,
>       yend = 0
>     ),
>     arrow = chain_arrow_head
>   ) +
>   ggplot2::geom_text(
>     ggplot2::aes(
>       x = middle,
>       y = 0.4,
>       label = derivative
>     ),
>     colour = "#0072B2",
>     parse = TRUE
>   ) +
>   ggplot2::geom_text(
>     ggplot2::aes(
>       x = middle,
>       y = -0.4,
>       label = rule
>     ),
>     parse = TRUE
>   ) +
>   ggplot2::geom_text(
>     ggplot2::aes(
>       x = place,
>       y = 0,
>       label = value
>     ),
>     data = chain_values,
>     size = 6
>   ) +
>   ggplot2::ylim(-0.7, 0.7) +
>   ggplot2::theme_void()
> ```
>
> > **NOTE:**
> >
> > [![The letters x, u, v and y in a row, joined by arrows that point right. Below the arrows are the functions 4x, u squared and sine of v. Above them are their derivatives 4, 2u and cosine of v.](calculus-derivatives_files/figure-html/fig-chain-rule-three-3.png)](calculus-derivatives_files/figure-html/fig-chain-rule-three-3.png "Figure 9: The three functions of Example 13, one arrow each. The function is below its arrow, and its derivative is above. The derivative of y with respect to x is the product of the three derivatives above the arrows.")
> >
> > Figure 9: The three functions of [Example 13](#exm-chain-rule-three), one arrow each. The function is below its arrow, and its [derivative](#def-derivative) is above. The derivative of y with respect to x is the product of the three derivatives above the arrows.

> **NOTE:**
>
> **Exercise 7 (Derivative of the standard Gaussian kernel)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.5.
>
> Find the derivative of
>
> $$f(x) = {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}$$

> **NOTE:**
>
> *Solution 7*. Apply the chain rule ([Theorem 10](#thm-chain-rule)) with outer function ${\operatorname{exp}\mathopen{}\left\{u\right\}\mathclose{}}$ and inner function $u(x) = -x^2/2$. Since $\frac{d }{d u}{\operatorname{exp}\mathopen{}\left\{u\right\}\mathclose{}} = {\operatorname{exp}\mathopen{}\left\{u\right\}\mathclose{}}$ ([Theorem 5](#thm-deriv-exp)) and $u'(x) = -x$:
>
> $$\begin{aligned}
> f'(x)
> &= u'(x){\operatorname{exp}\mathopen{}\left\{u(x)\right\}\mathclose{}} \\
> &= -x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}
> \end{aligned}$$

> **NOTE:**
>
> **Theorem 11 (Derivative of the standard Gaussian kernel)** For $f(x) = {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}$ and every $x \in \mathbb{R}$,
>
> $$f'(x) = -x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}$$

> **NOTE:**
>
> *Proof*. This is the solution to [Exercise 7](#exr-miller-deriv-gaussian-kernel), worked in [Solution 7](#sol-miller-deriv-gaussian-kernel).

> **NOTE:**
>
> **Exercise 8 (Second derivative of the Gaussian kernel)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.6.
>
> Find the second derivative of
>
> $$f(x) = {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}$$

> **NOTE:**
>
> *Solution 8*. From [Theorem 11](#thm-deriv-gaussian-kernel), the first derivative is $f'(x) = -x{\operatorname{exp}\mathopen{}\left\{-x^2/2\right\}\mathclose{}}$. Apply the product rule ([Theorem 8](#thm-product-rule)) to $u(x) = -x$ and $v(x) = {\operatorname{exp}\mathopen{}\left\{-x^2/2\right\}\mathclose{}}$:
>
> $$\begin{aligned}
> u'(x) &= -1
> \\
> v'(x) &= -x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}
> \end{aligned}$$
>
> Therefore:
>
> $$\begin{aligned}
> f''(x) &= u'(x)v(x) + u(x)v'(x)
> \\
> &= (-1){\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}} + (-x)\mathopen{}\left[-x{\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}\right]\mathclose{}
> \\
> &= (x^2 - 1){\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}
> \end{aligned}$$

> **NOTE:**
>
> **Theorem 12 (Second derivative of the standard Gaussian kernel)** For $f(x) = {\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}$ and every $x \in \mathbb{R}$,
>
> $$f''(x) = (x^2 - 1){\operatorname{exp}\mathopen{}\left\{-\frac{x^2}{2}\right\}\mathclose{}}$$

> **NOTE:**
>
> *Proof*. This is the solution to [Exercise 8](#exr-miller-deriv-second-gaussian-kernel), worked in [Solution 8](#sol-miller-deriv-second-gaussian-kernel).

> **NOTE:**
>
> **Exercise 9 (Combining product and chain rules)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.7.
>
> Find the derivative of
>
> $$f(x) = {\operatorname{exp}\mathopen{}\left\{x^8\right\}\mathclose{}}\cos(3x^4)$$

> **NOTE:**
>
> *Solution 9*. Apply the product rule ([Theorem 8](#thm-product-rule)) to $u(x) = {\operatorname{exp}\mathopen{}\left\{x^8\right\}\mathclose{}}$ and $v(x) = \cos(3x^4)$:
>
> $$f'(x) = u'(x)v(x) + u(x)v'(x)$$
>
> Compute $u'(x)$ and $v'(x)$ via the chain rule ([Theorem 10](#thm-chain-rule)):
>
> $$\begin{aligned}
> u'(x) &= 8x^7 {\operatorname{exp}\mathopen{}\left\{x^8\right\}\mathclose{}}
> \\
> v'(x) &= -12x^3 \sin(3x^4)
> \end{aligned}$$
>
> Substitute both derivatives into the product rule:
>
> $$\begin{aligned}
> f'(x) &= 8x^7 {\operatorname{exp}\mathopen{}\left\{x^8\right\}\mathclose{}}\cos(3x^4) - 12x^3 {\operatorname{exp}\mathopen{}\left\{x^8\right\}\mathclose{}}\sin(3x^4)
> \\
> &= 4x^3 {\operatorname{exp}\mathopen{}\left\{x^8\right\}\mathclose{}}\mathopen{}\left[2x^4 \cos(3x^4) - 3\sin(3x^4)\right]\mathclose{}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 10 (Generalized power rule)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.13.
>
> Find the derivative of
>
> $$\begin{aligned}
> f(x)
> &= \sqrt[3]{(5x - 2)^2} \\
> &= (5x - 2)^{2/3}
> \end{aligned}$$
>
> for $x \ne 2/5$.

> **NOTE:**
>
> *Solution 10*. Apply the generalized power rule $\frac{d }{d x}[g(x)]^r = r[g(x)]^{r-1}g'(x)$ with $g(x) = 5x - 2$ and $r = 2/3$:
>
> $$\begin{aligned}
> f'(x)
> &= \frac{2}{3}(5x - 2)^{2/3 - 1} \cdot 5 \\
> &= \frac{10}{3}(5x - 2)^{-1/3} \\
> &= \frac{10}{3(5x - 2)^{1/3}}
> \end{aligned}$$
>
> *Remark:* Omitting the inner derivative $g'(x) = 5$ is a frequent mistake when applying the generalized power rule.

> **NOTE:**
>
> **Corollary 1 (Chain rule for logarithms)** If $f$ is [differentiable at](#def-differentiable) $x$ and $f(x) > 0$, then
>
> $$\frac{d }{d x}{\operatorname{log}\mathopen{}\left\{f(x)\right\}\mathclose{}} = \frac{f'(x)}{f(x)}$$

> **NOTE:**
>
> *Proof*. Apply [Theorem 10](#thm-chain-rule) and [Theorem 4](#thm-deriv-log):
>
> $$\begin{aligned}
> \frac{d }{d x}{\operatorname{log}\mathopen{}\left\{f(x)\right\}\mathclose{}}
> &= f'(x) \cdot{\operatorname{log}'\mathopen{}\left\{f(x)\right\}\mathclose{}}
> && \text{(chain rule, with } g = f \text{ and outer function } \log \text{)}
> \\
> &= f'(x) \cdot\frac{1}{f(x)}
> && \text{(derivative of } \log \text{, valid because } f(x) > 0 \text{)}
> \\
> &= \frac{f'(x)}{f(x)}
> && \text{(multiply)}
> \end{aligned}$$

> **TIP:**
>
> Jon Krohn’s “Calculus for Machine Learning” YouTube playlist has videos on this rule and on exercises that combine it with the other rules:
>
> - [The Chain Rule for Derivatives](https://www.youtube.com/watch?v=zFOD3NR5I4Q&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [The Power Rule on a Function Chain](https://www.youtube.com/watch?v=JXG4g196cG0&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)
> - [Advanced Exercises on Derivative Rules](https://www.youtube.com/watch?v=Qkyq95jYj9w&list=PLRDl2inPrWQVu2OvnTvtkRpJ-wz-URMJx)

> **NOTE:**
>
> **Exercise 11 (Chain rule with logarithm)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.3.
>
> Find the derivative of
>
> $$f(x) = \log(1 - x^2)$$
>
> for $x \in (-1, 1)$.

> **NOTE:**
>
> *Solution 11*. Apply the chain rule for logarithms ([Corollary 1](#cor-deriv-log-chain)): if $g(x) = 1 - x^2$, then $g'(x) = -2x$, and
>
> $$\begin{aligned}
> f'(x)
> &= \frac{g'(x)}{g(x)} \\
> &= -\frac{2x}{1 - x^2}
> \end{aligned}$$
>
> *Remark:* A common pitfall in chain rule problems is evaluating the outer derivative at $x$ rather than at the inner value $g(x)$. The denominator is $g(x) = 1 - x^2$, not $x$.

> **NOTE:**
>
> **Exercise 12 (Second derivative with an added constant)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.9.
>
> Find the second derivative of
>
> $$f(x) = \log x + \sqrt{162}$$
>
> for $x > 0$.

> **NOTE:**
>
> *Solution 12*. Because $\sqrt{162}$ is constant with respect to $x$, its derivative is zero ([Theorem 1](#thm-deriv-const)):
>
> $$\begin{aligned}
> f'(x)
> &= \frac{1}{x} \\
> &= x^{-1}
> \end{aligned}$$
>
> Differentiating again via the power rule ([Theorem 3](#thm-deriv-polynomial)):
>
> $$\begin{aligned}
> f''(x)
> &= -x^{-2} \\
> &= -\frac{1}{x^2}
> \end{aligned}$$

# 3 Studying a new function

> **NOTE:**
>
> **Definition 17 (Logarithmic derivative)** The **logarithmic derivative** $\frac{f'(x)}{f(x)}$ of a function $f$ of a real variable equals $\frac{d }{d x}{\operatorname{log}\mathopen{}\left\{f(x)\right\}\mathclose{}}$ by [Corollary 1](#cor-deriv-log-chain) and measures the rate of change of $f$ relative to its size; it needs $f(x) > 0$, and for $f(x) < 0$ the same expression is the derivative of ${\operatorname{log}\mathopen{}\left\{\mathopen{}\left|f(x)\right|\mathclose{}\right\}\mathclose{}}$.

> **NOTE:**
>
> **Definition 18 (Profile of a function)** The **profile** of a function $f$ of a real variable is the list of related functions and values to work out when meeting $f$ for the first time:
>
> - the logarithm ${\operatorname{log}\mathopen{}\left\{f(x)\right\}\mathclose{}}$, where $f(x) > 0$;
> - the derivatives $f'(x)$, $f''(x)$, and so on, as far as they are informative;
> - the [logarithmic derivative](#def-logarithmic-derivative) $\frac{f'(x)}{f(x)}$;
> - the [inverse function](https://morrison-lab.github.io/mcs/functions.html#def-inverse-function) $f^{-1}$, which exists on the [image](https://morrison-lab.github.io/mcs/functions.html#def-image) of $f$ when $f$ is one-to-one, and otherwise only after restricting the domain of $f$;
> - the complement $1 - f(x)$, which is informative when $f$ takes values in $[0, 1]$, as a probability does;
> - the reciprocal $\frac{1}{f(x)}$, where $f(x) \neq 0$ (not to be confused with $f^{-1}$);
> - an antiderivative of $f$, a function $F$ with $F' = f$ ([integration](calculus-integration.llms.md#sec-integration));
> - the values $f(0)$ and $f(1)$, and the limits of $f(x)$ as $x \to \infty$ and as $x \to -\infty$, at each of these that lies in the domain of $f$ or exists;
> - the graph of $f$.

> **NOTE:**
>
> **Example 14 (The profile of the logistic function)** The **logistic function** (also called $\operatorname{expit}$ or the sigmoid) is
>
> $$f(x) = \frac{1}{1 + e^{-x}}.$$
>
> The profile in [Definition 18](#def-function-profile) of $f$ is as follows. Write $E = e^{-x}$, so that $f = \frac{1}{1 + E}$ and $1 - f = \frac{E}{1 + E}$.
>
> - **Logarithm:** ${\operatorname{log}\mathopen{}\left\{f(x)\right\}\mathclose{}} = -{\operatorname{log}\mathopen{}\left\{1 + e^{-x}\right\}\mathclose{}}$, defined for every real $x$ because $f(x) > 0$.
>
> - **Derivative:** by the chain rule,
>
>   $$\begin{aligned}
>   f'(x)
>   &= \frac{e^{-x}}{\mathopen{}\left(1 + e^{-x}\right)\mathclose{}^2}
>   && \text{(chain rule applied to } (1 + e^{-x})^{-1} \text{)} \\
>   &= \frac{1}{1 + E} \cdot \frac{E}{1 + E}
>   && \text{(split the square)} \\
>   &= f(x)\,\mathopen{}\left(1 - f(x)\right)\mathclose{}.
>   && \text{(identify } f \text{ and } 1 - f \text{)}
>   \end{aligned}$$
>
>   Differentiating again with the product rule gives $f''(x) = f'(1 - f) - f f' = f(x)\mathopen{}\left(1 - f(x)\right)\mathclose{}\mathopen{}\left(1 - 2f(x)\right)\mathclose{}$.
>
> - **Logarithmic derivative:** $\frac{f'(x)}{f(x)} = 1 - f(x)$, so the relative rate of change of $f$ is the complement of $f$ itself.
>
> - **Inverse:** for $y \in (0, 1)$, solving $y = \frac{1}{1 + e^{-x}}$ for $x$ gives
>
>   $$\begin{aligned}
>   \frac{1}{y} &= 1 + e^{-x} \\
>   e^{-x} &= \frac{1 - y}{y} \\
>   x &= {\operatorname{log}\mathopen{}\left\{\frac{y}{1 - y}\right\}\mathclose{}}.
>   \end{aligned}$$
>
>   So $f^{-1}(y) = {\operatorname{logit}\mathopen{}\left\{y\right\}\mathclose{}}$, the log-odds. The inverse exists because $f' = f(1 - f) > 0$, so $f$ is strictly increasing and therefore one-to-one.
>
> - **Complement:** $1 - f(x) = \frac{e^{-x}}{1 + e^{-x}} = \frac{1}{e^{x} + 1} = f(-x)$.
>
> - **Reciprocal:** $\frac{1}{f(x)} = 1 + e^{-x}$.
>
> - **Antiderivative:** $F(x) = {\operatorname{log}\mathopen{}\left\{1 + e^{x}\right\}\mathclose{}}$ satisfies $F'(x) = \frac{e^{x}}{1 + e^{x}} = f(x)$, so $\int f(x)\,dx = {\operatorname{log}\mathopen{}\left\{1 + e^{x}\right\}\mathclose{}} + C$.
>
> - **Key values:** $f(0) = \frac{1}{1 + 1} = \frac{1}{2}$ and $f(1) = \frac{1}{1 + e^{-1}}$. As $x \to \infty$, $e^{-x} \to 0$, so $f(x) \to 1$; as $x \to -\infty$, $e^{-x} \to \infty$, so $f(x) \to 0$.
>
> The code checks these results numerically, using the base R functions [`plogis()`](https://rdrr.io/r/stats/Logistic.html) for $f$ and [`qlogis()`](https://rdrr.io/r/stats/Logistic.html) for $f^{-1}$, and [`D()`](https://rdrr.io/r/stats/deriv.html) to differentiate symbolically.
>
> ``` downlit
> f <- plogis
> x <- c(-2, -0.5, 0, 1, 3)
>
> f_expr <- quote(1 / (1 + exp(-x)))
> f_prime <- eval(D(f_expr, "x"), list(x = x))
> f_second <- eval(D(D(f_expr, "x"), "x"), list(x = x))
>
> checks <- c(
>   derivative = max(abs(f_prime - f(x) * (1 - f(x)))),
>   second_derivative = max(abs(f_second - f(x) * (1 - f(x)) * (1 - 2 * f(x)))),
>   log_derivative = max(abs(f_prime / f(x) - (1 - f(x)))),
>   inverse = max(abs(qlogis(f(x)) - x)),
>   complement = max(abs(1 - f(x) - f(-x))),
>   reciprocal = max(abs(1 / f(x) - (1 + exp(-x)))),
>   antiderivative = abs(
>     integrate(f, 0, 1)$value - (log(1 + exp(1)) - log(2))
>   )
> )
> signif(checks, 3)
> #>        derivative second_derivative    log_derivative           inverse 
> #>          1.46e-16          1.18e-16          1.53e-16          3.11e-15 
> #>        complement        reciprocal    antiderivative 
> #>          1.46e-16          0.00e+00          0.00e+00
> stopifnot(all(checks < 1e-14))
>
> key_values <- c(f(0), f(1), f(10), f(-10))
> ```
>
> Each entry of `checks` is the largest discrepancy between a formula above and a numerical computation; every one is below $10^{-14}$ (the chunk stops with an error otherwise), which is rounding error. The key values are $f(0) =$ 0.5 and $f(1) \approx$ 0.7311. At $x = 10$ and $x = -10$ the function is already close to its limits, $f(10) \approx$ 0.99995 and $f(-10) \approx$ 0.0000454. [Figure 10](#fig-function-profile-logistic) graphs $f$, $f'$ and ${\operatorname{log}\mathopen{}\left\{f\right\}\mathclose{}}$.
>
> Show code
>
> ``` downlit
> grid <- seq(-6, 6, length.out = 241)
> panels <- data.frame(
>   x = rep(grid, 3),
>   panel = factor(
>     rep(c("f(x)", "f'(x)", "log f(x)"), each = length(grid)),
>     levels = c("f(x)", "f'(x)", "log f(x)")
>   ),
>   value = c(f(grid), f(grid) * (1 - f(grid)), log(f(grid)))
> )
> ggplot2::ggplot(panels) +
>   ggplot2::aes(x = x, y = value) +
>   ggplot2::geom_line() +
>   ggplot2::facet_wrap(~panel, scales = "free_y") +
>   ggplot2::labs(x = "Input, x", y = NULL)
> ```
>
> > **NOTE:**
> >
> > [![Three panels over x from -6 to 6. The first, the logistic function, rises in an S shape from near 0 to near 1 and passes through 0.5 at x = 0. The second, its derivative, is a bell-shaped bump with maximum 0.25 at x = 0 and tails near 0. The third, the logarithm of the logistic function, increases from a steep line of slope 1 on the left and flattens toward 0 on the right.](calculus-derivatives_files/figure-html/fig-function-profile-logistic-1.png)](calculus-derivatives_files/figure-html/fig-function-profile-logistic-1.png "Figure 10: The logistic function, its derivative and its logarithm")
> >
> > Figure 10: The logistic function, its derivative and its logarithm

# 4 Tangent lines

> **NOTE:**
>
> **Definition 19 (Tangent line)** Let $f$ be differentiable at $c$ ([Definition 8](#def-differentiable)). The **tangent line** to the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ at $c$ is the graph of the [affine function](algebra-polynomials.llms.md#def-affine-function)
>
> $$x \mapsto f(c) + f'(c)\,(x - c),$$
>
> the line through the [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(c, f(c))$ with [slope](algebra-polynomials.llms.md#def-slope) $f'(c)$. The slope $f'(c)$ is also called the **tangent slope** of $f$ at $c$.

> **NOTE:**
>
> **Example 15 (The tangent line to** $x^2$ at $1$) For $f(x) = x^2$ at $c = 1$, $f(1) = 1$ and $f'(1) = 2$ ([Example 8](#exm-derivative)), so the tangent line is the graph of
>
> $$\begin{aligned}
> x
> &\mapsto 1 + 2\,(x - 1)
> && \text{(substitute } f(1) = 1 \text{ and } f'(1) = 2 \text{)}
> \\
> &= 2x - 1
> && \text{(distribute, and } 1 - 2 = -1 \text{)}
> \end{aligned}$$
>
> At $x = 1.1$ the tangent line has height $2(1.1) - 1 = 1.2$, close to the curve’s height $f(1.1) = 1.21$; the gap, $1.21 - 1.2 = 0.01$, is $(1.1 - 1)^2$.

# 5 Linear approximation

For a [differentiable function](#def-differentiable) $f$ and a small step $\varepsilon$,

$$f(w + \varepsilon) \approx f(w) + \varepsilon\,\frac{d }{d w}f(w) \tag{16}$$

> **NOTE:**
>
> **Definition 20 (Linear approximation (first-order Taylor approximation, first-order Taylor expansion))** For a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f$ that is [differentiable at](#def-differentiable) $w$, the **linear approximation** of $f$ at $w$ [\[21\]](#ref-wikipedia_linear_approximation) (also called the **first-order Taylor approximation** or the **first-order Taylor expansion**) is the function of the step $\varepsilon$
>
> $$\hat{f}_w(\varepsilon) = f(w) + \varepsilon\,\frac{d }{d w}f(w)$$
>
> so [Equation 16](#eq-linear-approx) says $f(w + \varepsilon) \approx \hat{f}_w(\varepsilon)$ for small $\varepsilon$. [Figure 11](#fig-linear-approx) illustrates this approximation interactively for a [quadratic function](algebra-polynomials.llms.md#def-quadratic-polynomial).

> **NOTE:**
>
> *Remark 3* (The “linear” approximation is affine). The linear approximation $\hat{f}_w$ ([Definition 20](#def-linear-approximation)) is an [affine function](algebra-polynomials.llms.md#def-affine-function) of the step $\varepsilon$: its [slope](algebra-polynomials.llms.md#def-slope) is $\frac{d }{d w}f(w)$ and its [intercept](algebra-polynomials.llms.md#def-intercept) is $f(w)$. It is [linear](algebra-polynomials.llms.md#def-linear-function) in $\varepsilon$ only when $f(w) = 0$. The name “linear approximation” uses “linear” in the looser sense of elementary algebra ([remark](algebra-polynomials.llms.md#rem-linear-function-terminology)). Boyd and Vandenberghe [\[22\]](#ref-boyd2018vmls), section 2.2, treats the [first-order Taylor approximation](#def-linear-approximation) as an affine function for [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) of several variables as well.

> **NOTE:**
>
> Show code
>
> ``` js
> tanF = (w) => w * w - 4 * w + 7
> tanDf = (w) => 2 * w - 4
> tanPred = tanF(tanW) + tanEps * tanDf(tanW)
> tanExact = tanF(tanW + tanEps)
> ```
>
> Show code
>
> ``` js
> viewof tanW = Inputs.range([-1, 4], {value: 1, step: 0.05, label: "w"})
> viewof tanEps = Inputs.range([0.01, 2], {value: 0.5, transform: Math.log, label: "step \u03b5", format: d3.format(".3~f")})
> ```
>
> Show code
>
> ``` js
> md`At w = ${tanW.toFixed(2)}, f(w) = ${tanF(tanW).toFixed(4)} and f\u2032(w) = ${tanDf(tanW).toFixed(2)}.
>
> A step of \u03b5 = ${tanEps.toFixed(3)}:
>
> - predicted by the tangent line, f(w) + \u03b5 f\u2032(w) = ${tanPred.toFixed(4)};
> - exact, f(w + \u03b5) = ${tanExact.toFixed(4)};
> - error ${(tanExact - tanPred).toPrecision(3)}, and error / \u03b5\u00b2 = ${((tanExact - tanPred) / tanEps ** 2).toFixed(3)}.`
> ```
>
> Show code
>
> ``` js
> Plot.plot({
>   ariaLabel: 'The parabola f of w, ' +
>     'with the tangent line at the chosen w, ' +
>     'and two points above w plus epsilon: ' +
>     'one on the tangent line (the prediction) and one on the curve (the exact value), ' +
>     'joined by a red segment showing the error.',
>   width: 460, height: 340, grid: true,
>   x: {domain: [-1.5, 6.5], label: "w"},
>   y: {domain: [0, 20], label: "f(w)"},
>   marks: [
>     Plot.line(d3.range(-1.5, 6.51, 0.05), {x: (w) => w, y: tanF, stroke: "#555", strokeWidth: 2, clip: true}),
>     Plot.line([-1.5, 6.5], {x: (w) => w, y: (w) => tanF(tanW) + (w - tanW) * tanDf(tanW),
>                         stroke: "#1f77b4", strokeWidth: 2, strokeDasharray: "6,4", clip: true}),
>     Plot.ruleX([tanW + tanEps], {stroke: "#bbb", strokeDasharray: "2,3"}),
>     Plot.link([0], {x1: tanW + tanEps, x2: tanW + tanEps, y1: tanPred, y2: tanExact,
>                     stroke: "#d62728", strokeWidth: 3, clip: true}),
>     Plot.dot([[tanW, tanF(tanW)]], {x: (d) => d[0], y: (d) => d[1], r: 5, fill: "#222"}),
>     Plot.dot([[tanW + tanEps, tanPred]], {x: (d) => d[0], y: (d) => d[1], r: 4, fill: "#1f77b4", clip: true}),
>     Plot.dot([[tanW + tanEps, tanExact]], {x: (d) => d[0], y: (d) => d[1], r: 4, fill: "#555", clip: true})
>   ]
> })
> ```
>
> The dashed blue line is the tangent line ([Definition 19](#def-tangent-line)) at $w$; the red segment is the error of the prediction.
>
> Figure 11: The linear approximation [Equation 16](#eq-linear-approx) for $f(w) = w^2 - 4w + 7$, at any $w$ and step $\varepsilon$.

> **NOTE:**
>
> **Exercise 13 (Tangent line approximation)** Adapted from Miller [\[17\]](#ref-problifesavercalc), Question 1.1.8.
>
> Let $f(x) = 4x + \sqrt{2}\cos x$.
>
> Find $f'(x)$.

> **NOTE:**
>
> *Solution 13*. Differentiate each [term](algebra-sums.llms.md#def-term):
>
> $$f'(x) = 4 - \sqrt{2}\sin x$$

> **NOTE:**
>
> **Exercise 14 (Tangent line at a point)** In the setting of [Exercise 13](#exr-miller-deriv-tangent-line-approx), find the equation of the [tangent line](#def-tangent-line) to the curve $y = f(x)$ at $x = \pi/4$.

> **NOTE:**
>
> *Solution 14*.
>
> Evaluate $f$ and $f'$ at $x_0 = \pi/4$:
>
> $$\begin{aligned}
> f(\pi/4) &= 4\mathopen{}\left(\frac{\pi}{4}\right)\mathclose{} + \sqrt{2}{\cos\mathopen{}\left(\frac{\pi}{4}\right)\mathclose{}} \\
> &= \pi + \sqrt{2}\mathopen{}\left(\frac{\sqrt{2}}{2}\right)\mathclose{} \\
> &= \pi + 1
> \\
> f'(\pi/4) &= 4 - \sqrt{2}{\sin\mathopen{}\left(\frac{\pi}{4}\right)\mathclose{}} \\
> &= 4 - \sqrt{2}\mathopen{}\left(\frac{\sqrt{2}}{2}\right)\mathclose{} \\
> &= 4 - 1 \\
> &= 3
> \end{aligned}$$
>
> Using the point-slope formula, the tangent line at $(\pi/4, \pi + 1)$ is:
>
> $$y - (\pi + 1) = 3\mathopen{}\left(x - \frac{\pi}{4}\right)\mathclose{} \implies y = \pi + 1 + 3\mathopen{}\left(x - \frac{\pi}{4}\right)\mathclose{}$$

> **NOTE:**
>
> **Exercise 15 (Approximate with the tangent line)** Use the [tangent line](#def-tangent-line) from [Exercise 14](#exr-miller-deriv-tangent-line-approx-tangent) to approximate $f(\pi/4 + 0.01)$.

> **NOTE:**
>
> *Solution 15*. At $x = \pi/4 + 0.01$, the [linear approximation](#def-linear-approximation) ([Equation 16](#eq-linear-approx)) gives:
>
> $$f(\pi/4 + 0.01) \approx (\pi + 1) + 3(0.01) = \pi + 1.03 \approx 4.171593$$

> **NOTE:**
>
> **Exercise 16 (Check the approximation)** Compare the approximation in [Exercise 15](#exr-miller-deriv-tangent-line-approx-approx) with the exact [value](https://morrison-lab.github.io/mcs/functions.html#def-value) of $f(\pi/4 + 0.01)$.

> **NOTE:**
>
> *Solution 16*. The exact [value](https://morrison-lab.github.io/mcs/functions.html#def-value) is:
>
> $$f(\pi/4 + 0.01) = 4\mathopen{}\left(\frac{\pi}{4} + 0.01\right)\mathclose{} + \sqrt{2}{\cos\mathopen{}\left(\frac{\pi}{4} + 0.01\right)\mathclose{}} \approx 4.171543$$
>
> The approximation error is $|4.171593 - 4.171543| \approx 0.00005$, on the order of $(0.01)^2 = 10^{-4}$.

# Definitions on this page

- [Definition 1 (Limit of a function at a point)](#def-limit)
- [Definition 2 (Right-hand limit)](#def-right-hand-limit)
- [Definition 3 (Left-hand limit)](#def-left-hand-limit)
- [Definition 4 (One-sided limits)](#def-one-sided-limit)
- [Definition 5 (Forward difference)](#def-forward-difference)
- [Definition 6 (Forward-difference operator)](#def-forward-difference-operator)
- [Definition 7 (Difference quotient (average rate of change))](#def-difference-quotient)
- [Definition 8 (Differentiable function)](#def-differentiable)
- [Definition 9 (Derivative (rate of change))](#def-derivative)
- [Definition 10 (Lagrange’s notation)](#def-lagrange-notation)
- [Definition 11 (Leibniz notation)](#def-leibniz-notation)
- [Definition 12 (Right-hand derivative)](#def-right-hand-derivative)
- [Definition 13 (Left-hand derivative)](#def-left-hand-derivative)
- [Definition 14 (One-sided derivatives)](#def-one-sided-derivative)
- [Definition 15 (Second derivative)](#def-second-derivative)
- [Definition 16 (Smooth function (infinitely differentiable function))](#def-smooth-function)
- [Definition 17 (Logarithmic derivative)](#def-logarithmic-derivative)
- [Definition 18 (Profile of a function)](#def-function-profile)
- [Definition 19 (Tangent line)](#def-tangent-line)
- [Definition 20 (Linear approximation (first-order Taylor approximation, first-order Taylor expansion))](#def-linear-approximation)

Back to top

## References

\[1\]

Wikipedia contributors, “Limit of a function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Limit_of_a_function>

\[2\]

Wikipedia contributors, “One-sided limit — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/One-sided_limit>

\[3\]

Wikipedia contributors, “Finite difference — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Finite_difference>

\[4\]

Wikipedia contributors, “Difference quotient — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Difference_quotient>

\[5\]

Wikipedia contributors, “Differentiable function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Differentiable_function>

\[6\]

R. Larson and B. H. Edwards, *Calculus*, 11th ed. Boston, MA: Cengage Learning, 2018. Available: <https://www.cengage.com/c/calculus-11e-larson/>

\[7\]

Wikipedia contributors, “Derivative — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Derivative>

\[8\]

Wikipedia contributors, “Notation for differentiation — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Notation_for_differentiation>

\[9\]

Wikipedia contributors, “Numerical differentiation — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Numerical_differentiation>

\[10\]

Wikipedia contributors, “Semi-differentiability — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Semi-differentiability>

\[11\]

Wiktionary contributors, “Right-hand — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/right-hand>

\[12\]

Wiktionary contributors, “Derivative — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/derivative>

\[13\]

Wiktionary contributors, “Left-hand — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/left-hand>

\[14\]

Wikipedia contributors, “Second derivative — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Second_derivative>

\[15\]

Wikipedia contributors, “Smoothness — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Smoothness>

\[16\]

Wikipedia contributors, “Power rule — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Power_rule>

\[17\]

S. J. Miller, *The probability lifesaver: Calculus review problems*. 2016. Available: <https://web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/index.htm#:~:text=http%3A//web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/supplementalchap_calcreview.pdf>

\[18\]

Wikipedia contributors, “Product rule — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Product_rule>

\[19\]

Wikipedia contributors, “Quotient rule — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Quotient_rule>

\[20\]

Wikipedia contributors, “Chain rule — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Chain_rule>

\[21\]

Wikipedia contributors, “Linear approximation — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Linear_approximation>

\[22\]

S. Boyd and L. Vandenberghe, *Introduction to applied linear algebra: Vectors, matrices, and least squares*. Cambridge University Press, 2018. doi: [10.1017/9781108583664](https://doi.org/10.1017/9781108583664).
