# The Fundamental Theorem of Calculus

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-25 16:08:24 (PST)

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
> **Example 1 (The accumulation function of a constant)** Let ${g\mathopen{}\left(u\right)\mathclose{}} = 2$ on $[0, 3]$, which is [Riemann integrable](calculus-integration.llms.md#def-integrable) ([Example 12 in Antiderivatives and Integrability](calculus-integration.llms.md#exm-integrable-constant)). For $x\in (0, 3]$, the computation of [Example 12 in Antiderivatives and Integrability](calculus-integration.llms.md#exm-integrable-constant), with the [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) $[0, 3]$ replaced by $[0, x]$, gives
>
> $$\begin{aligned}
> {G\mathopen{}\left(x\right)\mathclose{}}
> &= \int_0^{x} 2\,du
> && \text{(definition of the accumulation function)}
> \\
> &= 2 \cdot(x- 0)
> && \text{(every Riemann sum is } 2 \text{ times the total width } x- 0 \text{)}
> \\
> &= 2 x
> && \text{(subtract)}
> \end{aligned}
> \tag{2}$$
>
> By definition ${G\mathopen{}\left(0\right)\mathclose{}} = 0$, which is also $2 \cdot 0$. For example,
>
> $$\begin{aligned}
> {G\mathopen{}\left(1.5\right)\mathclose{}} &= 2 \cdot 1.5 \\
> &= 3,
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
> **Theorem 1 (Fundamental Theorem of Calculus, Part 1 (derivative of an integral))** Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on a closed interval](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$. Then the [accumulation function](calculus-ftc.llms.md#def-accumulation-function) $G$ of $g$ from $\alpha$ is [differentiable on](calculus-derivatives.llms.md#def-differentiable) $[\alpha, \beta]$, and its [derivative](calculus-derivatives.llms.md#def-derivative) is $g$, for every $x\in [\alpha, \beta]$:
>
> $$\frac{\partial}{\partial x}{G\mathopen{}\left(x\right)\mathclose{}} = {g\mathopen{}\left(x\right)\mathclose{}} \tag{4}$$
>
> For $x\in (\alpha, \beta]$, writing out ${G\mathopen{}\left(x\right)\mathclose{}}$ by [Equation 1](#eq-accumulation-function) gives
>
> $$\frac{\partial}{\partial x}\int_{\alpha}^{x} {g\mathopen{}\left(u\right)\mathclose{}}\,du= {g\mathopen{}\left(x\right)\mathclose{}} \tag{5}$$
>
> [\[1\]](#ref-larsonCalc11e), Theorem 4.11, p. 288

> **NOTE:**
>
> *Remark 2* (Part 1 needs continuity only at the point). [Continuity](calculus-integration.llms.md#def-continuous) on all of $[\alpha, \beta]$ is a [sufficient condition](https://morrison-lab.github.io/mcs/chapters/propositional-logic.html#def-sufficient-condition) for [Equation 4](#eq-ftc-deriv-of-integral), but not a [necessary](https://morrison-lab.github.io/mcs/chapters/propositional-logic.html#def-necessary-condition) one. More generally, let $g$ be [integrable](calculus-integration.llms.md#def-integrable) on $[\alpha, \beta]$, and let $G$ be its [accumulation function](calculus-ftc.llms.md#def-accumulation-function) from $\alpha$. Then [Equation 4](#eq-ftc-deriv-of-integral) holds at every $x\in [\alpha, \beta]$ where $g$ is [continuous at](calculus-integration.llms.md#def-continuous) $x$, even if $g$ has [jump discontinuities](calculus-integration.llms.md#def-jump-discontinuity) elsewhere [\[2\]](#ref-rudin1976principles), Theorem 6.20, p. 133.

> **NOTE:**
>
> **Theorem 2 (Fundamental Theorem of Calculus, Part 2 (evaluation theorem))** Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on a closed interval](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$, and let $G$ be any [antiderivative](calculus-integration.llms.md#def-antiderivative) of $g$ on $[\alpha, \beta]$. Then
>
> $$\int_{\alpha}^{\beta} {g\mathopen{}\left(x\right)\mathclose{}}\,dx= {G\mathopen{}\left(\beta\right)\mathclose{}} - {G\mathopen{}\left(\alpha\right)\mathclose{}} \tag{6}$$
>
> Equivalently, with the [upper limit](algebra-sums.llms.md#def-upper-limit) $\beta$ replaced by any $x\in [\alpha, \beta]$, integrating the [derivative](calculus-derivatives.llms.md#def-derivative) of $G$ recovers the net change in $G$:
>
> $$\int_{\alpha}^{x} G'\mathopen{}\left(u\right)\mathclose{}\,du= {G\mathopen{}\left(x\right)\mathclose{}} - {G\mathopen{}\left(\alpha\right)\mathclose{}} \tag{7}$$
>
> In [Leibniz notation](calculus-derivatives.llms.md#def-leibniz-notation), the same equation is
>
> $$\int_{\alpha}^{x} \frac{d G}{d u}\,du= {G\mathopen{}\left(x\right)\mathclose{}} - {G\mathopen{}\left(\alpha\right)\mathclose{}} \tag{8}$$
>
> [\[3, Ch. 18\]](#ref-calclifesaver), [\[1\]](#ref-larsonCalc11e), Theorem 4.9, p. 282

> **NOTE:**
>
> *Remark 3* (Part 2 allows any antiderivative). By [Theorem 1](#thm-ftc-part1), the [accumulation function](calculus-ftc.llms.md#def-accumulation-function) of a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $g$ that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$ is one [antiderivative](calculus-integration.llms.md#def-antiderivative) of $g$. Every other antiderivative gives the same difference in [Equation 6](#eq-ftc-part2).

> **NOTE:**
>
> **Example 2 (FTC Part 1 visualized: accumulation function for** ${g\mathopen{}\left(u\right)\mathclose{}} = 2u$)  
>
> Take ${g\mathopen{}\left(u\right)\mathclose{}} = 2u$ on $[0, 2]$. The [accumulation function](calculus-ftc.llms.md#def-accumulation-function) from $0$ is
>
> $$\begin{aligned}
> {G\mathopen{}\left(x\right)\mathclose{}} \;
> &\stackrel{\text{def}}{=}\; \int_0^{x} 2u\,du\; \\
> &=\; x^2 - 0^2 \; \\
> &=\; x^2,
> \end{aligned}
> \tag{9}$$
>
> where the second line is [Theorem 2](#thm-ftc-part2) with the [antiderivative](calculus-integration.llms.md#def-antiderivative) $u^2$ of $2u$. So ${G\mathopen{}\left(x\right)\mathclose{}} = x^2$, and indeed
>
> $$\begin{aligned}
> G'\mathopen{}\left(x\right)\mathclose{} &= 2x\\
> &= {g\mathopen{}\left(x\right)\mathclose{}},
> \end{aligned}
> \tag{10}$$
>
> as [Theorem 1](#thm-ftc-part1) predicts. [Figure 2](#fig-ftc-part1) shows $g$ and $G$ side by side. In [Figure 2 (a)](#fig-ftc-part1-left), the area under the [integrand](calculus-integration.llms.md#def-integrand) up to $x$ is ${G\mathopen{}\left(x\right)\mathclose{}}$. In [Figure 2 (b)](#fig-ftc-part1-right), the [tangent slope](calculus-derivatives.llms.md#def-tangent-line) of the accumulation function at $x$ is ${g\mathopen{}\left(x\right)\mathclose{}} = 2x$.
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
> > [![A straight line through the origin with slope 2. The triangle under it from 0 to 1.5 is shaded, and dashed vertical lines stand at 1, 1.5 and 2.](calculus-ftc_files/figure-html/ftc-part1-left-code-1.png)](calculus-ftc_files/figure-html/ftc-part1-left-code-1.png "Figure 2 (a): The integrand. The shaded area, from 0 to 1.5, is {G\mathopen{}\left(1.5\right)\mathclose{}}, or 2.25, and the vertical lines mark the upper limits 1, 1.5, 2.")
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
> > [![A parabola that rises from the origin, with a point and a short tangent segment at 1, 1.5 and 2. Each segment is steeper than the one before.](calculus-ftc_files/figure-html/ftc-part1-right-code-1.png)](calculus-ftc_files/figure-html/ftc-part1-right-code-1.png "Figure 2 (b): The accumulation function. The tangent line at each marked x has slope 2x.")
> >
> > \(b\) The [accumulation function](calculus-ftc.llms.md#def-accumulation-function). The [tangent line](calculus-derivatives.llms.md#def-tangent-line) at each marked $x$ has [slope](algebra-polynomials.llms.md#def-slope) $2x$.
> >
> > Figure 2: The [integrand](calculus-integration.llms.md#def-integrand) ${g\mathopen{}\left(u\right)\mathclose{}} = 2u$ and its [accumulation function](calculus-ftc.llms.md#def-accumulation-function) ${G\mathopen{}\left(x\right)\mathclose{}} = x^2$.

> **NOTE:**
>
> *Remark 4* (Books number the two parts differently). In Larson and Edwards [\[1, p. 282\]](#ref-larsonCalc11e), the Fundamental Theorem of Calculus is [the evaluation theorem](calculus-ftc.llms.md#thm-ftc-part2), and the Second Fundamental Theorem of Calculus on p. 288 is [the derivative of an integral](calculus-ftc.llms.md#thm-ftc-part1). So the first part here comes second in that book.

The two parts of the FTC together express that **differentiation and integration are inverse operations**:

- Part 1: differentiating the [integral](calculus-integration.llms.md#def-riemann-integral) of $g$ recovers $g$ ([Equation 5](#eq-ftc-deriv-of-integral-written-out)).
- Part 2: the integral of $g$ over $[\alpha, \beta]$ is the difference of any [antiderivative](calculus-integration.llms.md#def-antiderivative)’s values at the endpoints ([Equation 6](#eq-ftc-part2)), which rearranges to “integrating the [derivative](calculus-derivatives.llms.md#def-derivative) of $G$ recovers the net change in $G$” ([Equation 7](#eq-ftc-integral-of-deriv)).

The standard form of the FTC assumes that $g$ is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$. [Continuity](calculus-integration.llms.md#def-continuous) is [sufficient](https://morrison-lab.github.io/mcs/chapters/propositional-logic.html#def-sufficient-condition) but not strictly necessary, as [Remark 2](#rem-ftc-part1-weaker-condition) states. Since differentiability implies continuity ([Theorem 2 in Antiderivatives and Integrability](calculus-integration.llms.md#thm-diff-implies-cont)), the FTC applies in particular whenever $g$ is [differentiable](calculus-derivatives.llms.md#def-differentiable), a common situation in applied statistics.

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
> **Example 3 (Evaluating** $\int_1^3 2t\,dt$ with a bracket) $F(t) = t^2$ is an antiderivative of $f(t) = 2t$, since $\frac{\partial}{\partial t} t^2 = 2t$, so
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
> *Remark 5* (The evaluation bracket and the Fundamental Theorem of Calculus). With the [evaluation theorem](calculus-ftc.llms.md#thm-ftc-part2), if $g$ is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[\alpha, \beta]$, any [antiderivative](calculus-integration.llms.md#def-antiderivative) $G$ of $g$ on $[\alpha, \beta]$ gives
>
> $$\int_{\alpha}^{\beta} {g\mathopen{}\left(u\right)\mathclose{}}\,du= \mathopen{}\left[{G\mathopen{}\left(u\right)\mathclose{}}\right]\mathclose{}_{u=\alpha}^{u=\beta} \tag{11}$$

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
> **Theorem 3 (The integral of an odd function over a symmetric interval is zero)** Let $a$ be a positive number, and let $f$ be an [odd function](algebra-polynomials.llms.md#def-odd-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-a, a]$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $f$ over $[-a, a]$ is zero:
>
> $$\int_{-a}^{a} f(x)\,dx = 0.
> \tag{12}$$
>
> [\[5\]](#ref-wikipedia_even_odd_functions)

> **NOTE:**
>
> *Proof*. By [Theorem 1](#thm-ftc-part1), $f$ has an [antiderivative](calculus-integration.llms.md#def-antiderivative) $F$ on $[-a, a]$: its [accumulation function](#def-accumulation-function) from $-a$. Let $G(x) = F(-x)$ for $x \in [-a, a]$. By the [chain rule](calculus-derivatives.llms.md#thm-chain-rule), with [inner function](https://morrison-lab.github.io/mcs/functions.html#def-inner-function) $x \mapsto -x$,
>
> $$\begin{aligned}
> G'(x) &= -F'(-x) \\
> &= -f(-x) \\
> &= f(x),
> \end{aligned}
> \tag{13}$$
>
> where the last step uses [Equation 19 in Polynomials, Affine Functions and Series](algebra-polynomials.llms.md#eq-odd-function). So $G$ is also an antiderivative of $f$ on $[-a, a]$. Let $I$ denote the [integral](calculus-integration.llms.md#def-riemann-integral) in [Equation 12](#eq-integral-odd-function). Applying [Theorem 2](#thm-ftc-part2) once with $F$ and once with $G$ gives
>
> $$\begin{aligned}
> I &= G(a) - G(-a) \\
> &= F(-a) - F(a) \\
> &= -\mathopen{}\left(F(a) - F(-a)\right)\mathclose{} \\
> &= -I.
> \end{aligned}
> \tag{14}$$
>
> So $2I = 0$, and $I = 0$.

> **NOTE:**
>
> **Example 4 (The integral of** $x^3$ over ${\mathopen{}\left[-2, 2\right]\mathclose{}}$) The cube function $f(x) = x^3$ is an [odd function](algebra-polynomials.llms.md#def-odd-function), as [the example on the polynomials page](algebra-polynomials.llms.md#exm-odd-function) shows, and is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-2, 2]$, so [Theorem 3](#thm-integral-odd-function) gives $\int_{-2}^{2} x^3\,dx = 0$ without computing an [antiderivative](calculus-integration.llms.md#def-antiderivative). [Theorem 2](#thm-ftc-part2) confirms the value, with the antiderivative $x^4 / 4$:
>
> $$\begin{aligned}
> \int_{-2}^{2} x^3\,dx &= \mathopen{}\left[\frac{x^4}{4}\right]\mathclose{}_{-2}^{2} \\
> &= \frac{16}{4} - \frac{16}{4} \\
> &= 0.
> \end{aligned}
> \tag{15}$$

> **NOTE:**
>
> **Theorem 4 (The integral of an even function over a symmetric interval is twice its integral over the right half)** Let $a$ be a positive number, and let $f$ be an [even function](algebra-polynomials.llms.md#def-even-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-a, a]$. Then the [integral](calculus-integration.llms.md#def-riemann-integral) of $f$ over $[-a, a]$ is twice its integral over $[0, a]$:
>
> $$\int_{-a}^{a} f(x)\,dx = 2 \int_{0}^{a} f(x)\,dx.
> \tag{16}$$
>
> [\[5\]](#ref-wikipedia_even_odd_functions)

> **NOTE:**
>
> *Proof*. By [Theorem 1](#thm-ftc-part1), $f$ has an [antiderivative](calculus-integration.llms.md#def-antiderivative) $F$ on $[-a, a]$: its [accumulation function](#def-accumulation-function) from $-a$. Let $G(x) = -F(-x)$ for $x \in [-a, a]$. By the [chain rule](calculus-derivatives.llms.md#thm-chain-rule), with [inner function](https://morrison-lab.github.io/mcs/functions.html#def-inner-function) $x \mapsto -x$,
>
> $$\begin{aligned}
> G'(x) &= F'(-x) \\
> &= f(-x) \\
> &= f(x),
> \end{aligned}
> \tag{17}$$
>
> where the last step uses [Equation 17 in Polynomials, Affine Functions and Series](algebra-polynomials.llms.md#eq-even-function). So $G$ is also an antiderivative of $f$ on $[-a, a]$. Applying [Theorem 2](#thm-ftc-part2) on $[-a, 0]$ once with $F$ and once with $G$ gives
>
> $$\begin{aligned}
> F(0) - F(-a) &= G(0) - G(-a) \\
> &= -F(0) + F(a) \\
> &= F(a) - F(0).
> \end{aligned}
> \tag{18}$$
>
> Then, by [Theorem 2](#thm-ftc-part2) on $[-a, a]$ and on $[0, a]$,
>
> $$\begin{aligned}
> \int_{-a}^{a} f(x)\,dx &= F(a) - F(-a) \\
> &= \mathopen{}\left(F(a) - F(0)\right)\mathclose{} + \mathopen{}\left(F(0) - F(-a)\right)\mathclose{} \\
> &= 2 \mathopen{}\left(F(a) - F(0)\right)\mathclose{} \\
> &= 2 \int_{0}^{a} f(x)\,dx,
> \end{aligned}
> \tag{19}$$
>
> where the third line uses [Equation 18](#eq-integral-even-function-halves).

> **NOTE:**
>
> **Example 5 (The integral of** $x^2$ over ${\mathopen{}\left[-1, 1\right]\mathclose{}}$) The [square](algebra-basics.llms.md#def-square) function $f(x) = x^2$ is an [even function](algebra-polynomials.llms.md#def-even-function), as [the example on the polynomials page](algebra-polynomials.llms.md#exm-even-function) shows, and is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[-1, 1]$, so [Theorem 4](#thm-integral-even-function) gives
>
> $$\begin{aligned}
> \int_{-1}^{1} x^2\,dx &= 2 \int_{0}^{1} x^2\,dx \\
> &= 2 \mathopen{}\left[\frac{x^3}{3}\right]\mathclose{}_{0}^{1} \\
> &= 2 \cdot\frac{1}{3} \\
> &= \frac{2}{3}.
> \end{aligned}
> \tag{20}$$
>
> [Theorem 2](#thm-ftc-part2) on the whole [interval](https://morrison-lab.github.io/mcs/sets.html#def-interval) gives the same value: $\mathopen{}\left[x^3 / 3\right]\mathclose{}_{-1}^{1} = 1/3 - (-1/3) = 2/3$.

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
> **Example 6 (CDF and PDF of the exponential distribution)** In what follows, $f$ denotes the PDF and $F$ the CDF — the same letters as the antiderivative pair in [Definition 1 in Antiderivatives and Integrability](calculus-integration.llms.md#def-antiderivative), because the FTC will show $F$ is exactly an antiderivative of $f$.
>
> Let $T$ be a [random variable](https://morrison-lab.github.io/pds/random-variables.html#def-random-variable) with the [exponential distribution](https://morrison-lab.github.io/pds/random-variables.html#def-exponential) with rate ${\lambda}> 0$. Its [probability density function (PDF)](https://morrison-lab.github.io/pds/random-variables.html#def-pdf) is [\[6, Sec. II\]](#ref-kleinbaum2012survival), p. 295, “Survival and Hazard Functions for Selected Distributions”:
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
> See [Figure 3](#fig-exp-pdf-cdf).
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
> > [![](calculus-ftc_files/figure-html/exp-pdf-cdf-pdf-code-1.png)](calculus-ftc_files/figure-html/exp-pdf-cdf-pdf-code-1.png "Figure 3 (a): PDF with {\lambda}= 1; shaded area equals F(2) \approx 0.865.")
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
> > [![](calculus-ftc_files/figure-html/exp-pdf-cdf-cdf-code-1.png)](calculus-ftc_files/figure-html/exp-pdf-cdf-cdf-code-1.png "Figure 3 (b): CDF with {\lambda}= 1; point marks F(2) \approx 0.865.")
> >
> > \(b\) CDF with ${\lambda}= 1$; point marks $F(2) \approx 0.865$.
> >
> > Figure 3: Exponential distribution with ${\lambda}= 1$. Left: the PDF $f(t) = {\lambda}\text{e}^{-{\lambda}t}$; the shaded area under the curve from $0$ to $2$ equals $F(2) \approx 0.865$. Right: the CDF $F(t) = 1 - \text{e}^{-{\lambda}t}$; the dashed lines mark the value $F(2)$ computed via FTC Part 2.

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
> **Theorem 5 (Convolution of two uniform densities)** Let $f(x) = \mathbb{1}_{[0, 1]}(x)$ be the indicator of the unit interval. Then for every $x \in \mathbb{R}$,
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
> $$\Gamma(s) \stackrel{\text{def}}{=}\int_0^\infty u^{s - 1} \text{e}^{-u} \, du \tag{21}$$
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
> > [![The graph of the gamma function for s from 0.2 to 4.5. The curve starts high near s = 0.2, falls to a minimum of about 0.89 near s = 1.46, passes through the points (1, 1) and (2, 1), and then rises steeply, reaching 6 at s = 4.](calculus-ftc_files/figure-html/gamma-function-plot-1.png)](calculus-ftc_files/figure-html/gamma-function-plot-1.png "Figure 4: The graph of the gamma function \Gamma on [0.2, 4.5].")
> >
> > Figure 4: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [gamma function](#def-gamma-function) $\Gamma$ on $[0.2, 4.5]$.

> **NOTE:**
>
> **Example 7 (The gamma function at 1)** At $s = 1$, the [gamma function](#def-gamma-function) is $1$:
>
> $$\begin{aligned}
> \Gamma(1)
> &= \int_0^\infty u^{1 - 1} \text{e}^{-u} \, du
> && (\text{}\href{#eq-gamma-function}{\text{Equation~21}}\text{ at } s = 1) \\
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
> \tag{22}$$
>
> [Figure 4](#fig-gamma-function) shows this value: the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $\Gamma$ passes through $(1, 1)$.

# Definitions on this page

- [Definition 1 (Accumulation function)](#def-accumulation-function)
- [Definition 2 (Evaluation bracket)](#def-evaluation-bracket)
- [Definition 3 (Gamma function)](#def-gamma-function)

Back to top

## References

\[1\]

R. Larson and B. H. Edwards, *Calculus*, 11th ed. Boston, MA: Cengage Learning, 2018. Available: <https://www.cengage.com/c/calculus-11e-larson/>

\[2\]

W. Rudin, *Principles of mathematical analysis*, 3rd ed. in International series in pure and applied mathematics. New York: McGraw-Hill, 1976.

\[3\]

A. D. Banner, *The calculus lifesaver : All the tools you need to excel at calculus*. in A princeton lifesaver study guide. Princeton, New Jersey: Princeton University Press, 2007. Available: <https://press.princeton.edu/books/paperback/9780691130880/the-calculus-lifesaver>

\[4\]

S. J. Miller, *The probability lifesaver: Calculus review problems*. 2016. Available: <https://web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/index.htm#:~:text=http%3A//web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/supplementalchap_calcreview.pdf>

\[5\]

Wikipedia contributors, “Even and odd functions — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Even_and_odd_functions>

\[6\]

D. G. Kleinbaum and M. Klein, *Survival analysis: A self-learning text*, 3rd ed. Springer, 2012. doi: [10.1007/978-1-4419-6646-9](https://doi.org/10.1007/978-1-4419-6646-9).
