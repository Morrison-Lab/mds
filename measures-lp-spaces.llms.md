# $L^p$ Spaces

Code

Published

Last modified: 2027-01-01 11:07:05 (PST)

# 1 $L^p$ spaces for finite $p$

> **NOTE:**
>
> **Definition 1 (**$L^p$ norm ($p$-norm of a function)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). For any [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $p \ge 1$, the $L^p$ [norm](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#def-norm) of a [measurable function](measures-integrals.llms.md#def-measurable-function) $f : S \to \mathbb{R}$ is:
>
> $$\mathopen{}\left\lVert f\right\rVert\mathclose{}_p \stackrel{\text{def}}{=}\mathopen{}\left(\int_S \mathopen{}\left|f\right|\mathclose{}^p \, d\mu\right)\mathclose{}^{1/p}.$$

> **NOTE:**
>
> **Example 1 (The** $L^1$ and $L^2$ norms of $x \mapsto x$ on the unit interval) Let $S = [0, 1]$ with the [Lebesgue measure](measures-measure-spaces.llms.md#def-lebesgue-measure) $\mu$, and let $f(x) = x$. By [Definition 1](#def-lp-norm),
>
> $$\begin{aligned}
> \mathopen{}\left\lVert f\right\rVert\mathclose{}_1
> &= \int_0^1 x \, dx \\
> &= \frac{1}{2},
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> \mathopen{}\left\lVert f\right\rVert\mathclose{}_2
> &= \mathopen{}\left(\int_0^1 x^2 \, dx\right)\mathclose{}^{1/2} \\
> &= \mathopen{}\left(\frac{1}{3}\right)\mathclose{}^{1/2}.
> \end{aligned}$$

> **NOTE:**
>
> Show code
>
> ``` downlit
> lpna_x_pf <- seq(0, 1, length.out = 201)
> lpna_p1_pf <- tibble::tibble(
>   x = lpna_x_pf, y = lpna_x_pf, panel = "p = 1: area = 1/2"
> )
> lpna_sq_pf <- lpna_x_pf^2
> lpna_p2_pf <- tibble::tibble(
>   x = lpna_x_pf, y = lpna_sq_pf, panel = "p = 2: area = 1/3"
> )
> lpna_curves_pf <- dplyr::bind_rows(lpna_p1_pf, lpna_p2_pf)
> lpna_aes_pf <- ggplot2::aes(x, y)
> ggplot2::ggplot(lpna_curves_pf, lpna_aes_pf) +
>   ggplot2::geom_area(fill = "#0072B2", alpha = 0.3) +
>   ggplot2::geom_line(colour = "#0072B2") +
>   ggplot2::facet_wrap(ggplot2::vars(panel)) +
>   ggplot2::labs(x = "x", y = "|f(x)|^p")
> ```
>
> Show code
>
> ``` python
> import matplotlib.pyplot as plt
> import numpy as np
>
> lpna_x_pf = np.linspace(0, 1, 201)
> fig, axes = plt.subplots(1, 2, figsize=(7, 3.5), sharey=True,
>                          layout="constrained")
> for ax, p, title in zip(axes, [1, 2], ["p = 1: area = 1/2", "p = 2: area = 1/3"]):
>     ax.fill_between(lpna_x_pf, lpna_x_pf**p, color="#0072B2", alpha=0.3)
>     ax.plot(lpna_x_pf, lpna_x_pf**p, color="#0072B2")
>     ax.set_title(title)
>     ax.set_xlabel("x")
> axes[0].set_ylabel("|f(x)|^p")
> plt.show()
> ```
>
> ## R
>
> [![Two side-by-side plots of a curve over x from 0 to 1, each with the area under the curve shaded blue. The left plot, titled p equals 1, shows the straight line from 0 at x of 0 to 1 at x of 1, with a shaded triangle of area one half. The right plot, titled p equals 2, shows the parabola from 0 to 1, with the shaded region under it of area one third.](measures-lp-spaces_files/figure-html/lp-norm-areas-r-1.png)](measures-lp-spaces_files/figure-html/lp-norm-areas-r-1.png "Figure 1: The area under \mathopen{}\left|f\right|\mathclose{}^p for f(x) = x on [0, 1] in Example 1. The area is \mathopen{}\left\lVert f\right\rVert\mathclose{}_p^p: 1/2 for p = 1 and 1/3 for p = 2, so \mathopen{}\left\lVert f\right\rVert\mathclose{}_2 = \sqrt{1/3}.")
>
> ## Python
>
> [![Two side-by-side plots of a curve over x from 0 to 1, each with the area under the curve shaded blue. The left plot, titled p equals 1, shows the straight line from 0 at x of 0 to 1 at x of 1, with a shaded triangle of area one half. The right plot, titled p equals 2, shows the parabola from 0 to 1, with the shaded region under it of area one third.](measures-lp-spaces_files/figure-html/lp-norm-areas-python-1.png)](measures-lp-spaces_files/figure-html/lp-norm-areas-python-1.png "Figure 1: The area under \mathopen{}\left|f\right|\mathclose{}^p for f(x) = x on [0, 1] in Example 1. The area is \mathopen{}\left\lVert f\right\rVert\mathclose{}_p^p: 1/2 for p = 1 and 1/3 for p = 2, so \mathopen{}\left\lVert f\right\rVert\mathclose{}_2 = \sqrt{1/3}.")
>
> Figure 1: The area under $\mathopen{}\left|f\right|\mathclose{}^p$ for $f(x) = x$ on $[0, 1]$ in [Example 1](#exm-lp-norm). The area is $\mathopen{}\left\lVert f\right\rVert\mathclose{}_p^p$: $1/2$ for $p = 1$ and $1/3$ for $p = 2$, so $\mathopen{}\left\lVert f\right\rVert\mathclose{}_2 = \sqrt{1/3}$.

> **NOTE:**
>
> **Definition 2 (**$\mathcal{L}^p$ space ($\mathcal{L}^p(S, \mathcal{S}, \mu)$)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). Let $p \ge 1$ be a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). The $\mathcal{L}^p$ space $\mathcal{L}^p(S, \mathcal{S}, \mu)$ is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of all [measurable functions](measures-integrals.llms.md#def-measurable-function) $f : S \to \mathbb{R}$ whose $L^p$ norm is less than $\infty$: $\mathopen{}\left\lVert f\right\rVert\mathclose{}_p < \infty$.

> **NOTE:**
>
> **Example 2 (An** $L^1$ function not in $L^2$) Consider the [interval](https://morrison-lab.github.io/mcs/sets.html#def-interval) $(0, 1)$ with the [Borel](measures-sigma-algebras.llms.md#def-borel-sigma-algebra) $\sigma$-algebra and [Lebesgue measure](measures-measure-spaces.llms.md#def-lebesgue-measure) $\mu$. Define $f : (0, 1) \to \mathbb{R}$ by $f(x) = x^{-1/2}$.
>
> 1.  For $p = 1$: $$\begin{aligned}
>     \mathopen{}\left\lVert f\right\rVert\mathclose{}_1
>     &= \int_0^1 x^{-1/2} \, dx \\
>     &= \mathopen{}\left[2 x^{1/2}\right]\mathclose{}_0^1 \\
>     &= 2 \\
>     &< \infty,
>     \end{aligned}$$ so $f \in \mathcal{L}^1((0, 1), \mu)$.
> 2.  For $p = 2$: $$\begin{aligned}
>     \mathopen{}\left|f(x)\right|\mathclose{}^2
>     &= \mathopen{}\left(x^{-1/2}\right)\mathclose{}^2 \\
>     &= \frac{1}{x}.
>     \end{aligned}$$ The [integral](measures-integrals.llms.md#def-integral) is: $$\begin{aligned}
>     \int_0^1 \frac{1}{x} \, dx
>     &= \lim_{\varepsilon\to 0^+} \mathopen{}\left[\ln x\right]\mathclose{}_\varepsilon^1 \\
>     &= \lim_{\varepsilon\to 0^+} (-\ln \varepsilon) \\
>     &= \infty.
>     \end{aligned}$$ So $\mathopen{}\left\lVert f\right\rVert\mathclose{}_2 = \infty$, so $f \notin \mathcal{L}^2((0, 1), \mu)$.
>
> This example shows that $\mathcal{L}^2 \subset \mathcal{L}^1$ on [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) of [finite measure](measures-measure-spaces.llms.md#def-finite-measure): a larger $p$ imposes stricter requirements near singularities.

> **NOTE:**
>
> Show code
>
> ``` downlit
> lpss_x_pf <- seq(0.01, 1, length.out = 400)
> lpss_root_pf <- lpss_x_pf^(-1 / 2)
> lpss_p1_pf <- tibble::tibble(
>   x = lpss_x_pf, y = lpss_root_pf, panel = "p = 1: area = 2"
> )
> lpss_inv_pf <- 1 / lpss_x_pf
> lpss_p2_pf <- tibble::tibble(
>   x = lpss_x_pf, y = lpss_inv_pf, panel = "p = 2: area = infinity"
> )
> lpss_curves_pf <- dplyr::bind_rows(lpss_p1_pf, lpss_p2_pf)
> lpss_aes_pf <- ggplot2::aes(x, y, fill = panel, colour = panel)
> lpss_colours_pf <- c("#0072B2", "#D55E00")
> lpss_ylim_pf <- c(0, 10)
> ggplot2::ggplot(lpss_curves_pf, lpss_aes_pf) +
>   ggplot2::geom_area(alpha = 0.3, colour = NA) +
>   ggplot2::geom_line() +
>   ggplot2::facet_wrap(ggplot2::vars(panel)) +
>   ggplot2::scale_fill_manual(values = lpss_colours_pf) +
>   ggplot2::scale_colour_manual(values = lpss_colours_pf) +
>   ggplot2::coord_cartesian(ylim = lpss_ylim_pf) +
>   ggplot2::guides(fill = "none", colour = "none") +
>   ggplot2::labs(x = "x", y = "|f(x)|^p")
> ```
>
> Show code
>
> ``` python
> import matplotlib.pyplot as plt
> import numpy as np
>
> lpss_x_pf = np.linspace(0.01, 1, 400)
> lpss_curves_pf = [
>     ("p = 1: area = 2", lpss_x_pf ** (-1 / 2), "#0072B2"),
>     ("p = 2: area = infinity", 1 / lpss_x_pf, "#D55E00"),
> ]
> fig, axes = plt.subplots(1, 2, figsize=(7, 3.5), sharey=True,
>                          layout="constrained")
> for ax, (title, y, colour) in zip(axes, lpss_curves_pf):
>     ax.fill_between(lpss_x_pf, y, color=colour, alpha=0.3)
>     ax.plot(lpss_x_pf, y, color=colour)
>     ax.set_title(title)
>     ax.set_xlabel("x")
>     ax.set_ylim(0, 10)
> #> <matplotlib.collections.FillBetweenPolyCollection object at 0x7fdba97d5590>
> #> [<matplotlib.lines.Line2D object at 0x7fdba97d56d0>]
> #> Text(0.5, 1.0, 'p = 1: area = 2')
> #> Text(0.5, 0, 'x')
> #> (0.0, 10.0)
> #> <matplotlib.collections.FillBetweenPolyCollection object at 0x7fdba97d5810>
> #> [<matplotlib.lines.Line2D object at 0x7fdba97d5950>]
> #> Text(0.5, 1.0, 'p = 2: area = infinity')
> #> Text(0.5, 0, 'x')
> #> (0.0, 10.0)
> axes[0].set_ylabel("|f(x)|^p")
> plt.show()
> ```
>
> ## R
>
> [![Two side-by-side plots over x from 0 to 1, with the vertical axis cut off at 10. The left plot, titled p equals 1, shows the curve one over the square root of x falling steeply from 10 at x of 0.01 to 1 at x of 1, with the area under it shaded blue; the area is 2. The right plot, titled p equals 2, shows the curve one over x, which rises past 10 just left of x of 0.1 and keeps climbing toward x of 0. The area under it is shaded vermilion and runs off the top of the plot, because its area is infinite.](measures-lp-spaces_files/figure-html/lp-space-singularity-r-3.png)](measures-lp-spaces_files/figure-html/lp-space-singularity-r-3.png "Figure 2: The area under \mathopen{}\left|f\right|\mathclose{}^p for f(x) = x^{-1/2} on (0, 1) in Example 2. The curve for p = 1 has area 2, so f \in \mathcal{L}^1. The curve for p = 2 keeps climbing toward x = 0 and its area is \infty, so f \notin \mathcal{L}^2. The plots cut the curves off at 10.")
>
> ## Python
>
> [![Two side-by-side plots over x from 0 to 1, with the vertical axis cut off at 10. The left plot, titled p equals 1, shows the curve one over the square root of x falling steeply from 10 at x of 0.01 to 1 at x of 1, with the area under it shaded blue; the area is 2. The right plot, titled p equals 2, shows the curve one over x, which rises past 10 just left of x of 0.1 and keeps climbing toward x of 0. The area under it is shaded vermilion and runs off the top of the plot, because its area is infinite.](measures-lp-spaces_files/figure-html/lp-space-singularity-python-1.png)](measures-lp-spaces_files/figure-html/lp-space-singularity-python-1.png "Figure 2: The area under \mathopen{}\left|f\right|\mathclose{}^p for f(x) = x^{-1/2} on (0, 1) in Example 2. The curve for p = 1 has area 2, so f \in \mathcal{L}^1. The curve for p = 2 keeps climbing toward x = 0 and its area is \infty, so f \notin \mathcal{L}^2. The plots cut the curves off at 10.")
>
> Figure 2: The area under $\mathopen{}\left|f\right|\mathclose{}^p$ for $f(x) = x^{-1/2}$ on $(0, 1)$ in [Example 2](#exm-lp-space). The curve for $p = 1$ has area $2$, so $f \in \mathcal{L}^1$. The curve for $p = 2$ keeps climbing toward $x = 0$ and its area is $\infty$, so $f \notin \mathcal{L}^2$. The plots cut the curves off at $10$.

> **NOTE:**
>
> **Definition 3 (Equal almost everywhere (**$f = g$ $\mu$-a.e.)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). Let $f, g : S \to \mathbb{R}$ be [measurable](measures-integrals.llms.md#def-measurable-function). The [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) $f$ and $g$ are **equal almost everywhere**, written $f = g$ $\mu$-a.e., if $f(s) = g(s)$ holds [almost everywhere](measures-measure-spaces.llms.md#def-almost-everywhere).

> **NOTE:**
>
> **Example 3 (A function that differs from** $0$ at one point) Let $S = \mathbb{R}$ with the [Lebesgue measure](measures-measure-spaces.llms.md#def-lebesgue-measure) $\mu$. Let $f(s) = 1$ if $s = 0$, and $f(s) = 0$ otherwise. The [set](https://morrison-lab.github.io/mcs/sets.html#def-set) ${\mathopen{}\left\{s : f(s) \neq 0\right\}\mathclose{}} = {\mathopen{}\left\{0\right\}\mathclose{}}$ has [measure zero](measures-measure-spaces.llms.md#def-measure-zero), so $f = 0$ [almost everywhere](measures-measure-spaces.llms.md#def-almost-everywhere) by [Definition 3](#def-equal-almost-everywhere).

> **NOTE:**
>
> **Definition 4 (**$L^p$ space ($L^p(S, \mathcal{S}, \mu)$, $L^p(\mu)$)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). Let $p \ge 1$ be a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). For each $f$ in the $\mathcal{L}^p$ space, let $[f]$ be the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of all [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) in $\mathcal{L}^p(S, \mathcal{S}, \mu)$ that are [equal almost everywhere](#def-equal-almost-everywhere) to $f$. The $L^p$ space $L^p(S, \mathcal{S}, \mu)$ (or simply $L^p(\mu)$) is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of all such [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) $[f]$, with the [norm](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#def-norm) $\mathopen{}\left\lVert[f]\right\rVert\mathclose{}_p \stackrel{\text{def}}{=}\mathopen{}\left\lVert f\right\rVert\mathclose{}_p$ ($L^p$ norm).

> **NOTE:**
>
> **Example 4 (The zero element of** $L^p$) Let $f$ be the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) in [Example 3](#exm-equal-almost-everywhere), which is $1$ at $s = 0$ and $0$ elsewhere. Then $f = 0$ [almost everywhere](measures-measure-spaces.llms.md#def-almost-everywhere), so $[f] = [0]$. Also $\mathopen{}\left\lVert f\right\rVert\mathclose{}_p = 0$ although $f \neq 0$, so $\mathopen{}\left\lVert f\right\rVert\mathclose{}_p = 0$ can hold for a nonzero element of $\mathcal{L}^p$; on $L^p(\mu)$, $\mathopen{}\left\lVert[f]\right\rVert\mathclose{}_p = 0$ only for $[f] = [0]$, as a [norm](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#def-norm) requires.

> **NOTE:**
>
> *Remark 1* (The $L^p$ norm is a norm only on the $L^p$ space). Despite its name, the $L^p$ norm $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{}_p$ is a [norm](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#def-norm) only on the $L^p$ space, where [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that are [equal almost everywhere](#def-equal-almost-everywhere) count as the same [element](https://morrison-lab.github.io/mcs/chapters/sets.html#def-element) ([Example 4](#exm-lp-space-zero)).

# 2 The $L^\infty$ space

> **NOTE:**
>
> **Definition 5 (Essential supremum norm (**$L^\infty$ norm)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). The **essential supremum norm** (or $L^\infty$ norm) of a [measurable function](measures-integrals.llms.md#def-measurable-function) $f : S \to \mathbb{R}$ is:
>
> $$\mathopen{}\left\lVert f\right\rVert\mathclose{}_\infty \stackrel{\text{def}}{=}\inf \mathopen{}\left\{ C \ge 0 : \mu(\mathopen{}\left\{s \in S : \mathopen{}\left|f(s)\right|\mathclose{} > C\right\}\mathclose{}) = 0 \right\}\mathclose{}.$$

> **NOTE:**
>
> **Example 5 (The essential supremum norm ignores a null set)** Let $S = [0, 1]$ with the [Lebesgue measure](measures-measure-spaces.llms.md#def-lebesgue-measure) $\mu$. Let $f(s) = 5$ if $s = 0$ and $f(s) = s$ otherwise. Then $\sup_s \mathopen{}\left|f(s)\right|\mathclose{} = 5$. For $C \ge 1$, the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) ${\mathopen{}\left\{s : \mathopen{}\left|f(s)\right|\mathclose{} > C\right\}\mathclose{}}$ is empty or ${\mathopen{}\left\{0\right\}\mathclose{}}$, so it has [measure zero](measures-measure-spaces.llms.md#def-measure-zero), and for $C < 1$ it has positive [measure](measures-measure-spaces.llms.md#def-measure). By [Definition 5](#def-essential-supremum-norm), $\mathopen{}\left\lVert f\right\rVert\mathclose{}_\infty = 1$.

> **NOTE:**
>
> Show code
>
> ``` downlit
> esn_x_pf <- seq(0, 1, length.out = 101)
> esn_line_pf <- tibble::tibble(x = esn_x_pf, y = esn_x_pf)
> esn_open_pf <- tibble::tibble(x = 0, y = 0)
> esn_spike_pf <- tibble::tibble(x = 0, y = 5)
> esn_aes_pf <- ggplot2::aes(x, y)
> ggplot2::ggplot(esn_line_pf, esn_aes_pf) +
>   ggplot2::geom_line(colour = "#0072B2") +
>   ggplot2::geom_point(data = esn_open_pf, shape = 1, size = 3) +
>   ggplot2::geom_point(data = esn_spike_pf, colour = "#D55E00", size = 3) +
>   ggplot2::geom_hline(yintercept = 1, linetype = "dashed") +
>   ggplot2::labs(x = "s", y = "f(s)")
> ```
>
> Show code
>
> ``` python
> import matplotlib.pyplot as plt
> import numpy as np
>
> esn_x_pf = np.linspace(0, 1, 101)
> fig, ax = plt.subplots(figsize=(5, 3.5), layout="constrained")
> ax.plot(esn_x_pf, esn_x_pf, color="#0072B2")
> ax.plot(0, 0, marker="o", markerfacecolor="white", color="black")
> ax.plot(0, 5, marker="o", color="#D55E00")
> ax.axhline(1, linestyle="dashed", color="black")
> ax.set_xlabel("s")
> ax.set_ylabel("f(s)")
> plt.show()
> ```
>
> ## R
>
> [![Plot of a function on x from 0 to 1. A solid blue diagonal line rises from an open circle at the origin to the point 1 at x of 1. A single vermilion filled point sits far above, at the value 5 at x of 0. A dashed horizontal line at height 1 marks the essential supremum.](measures-lp-spaces_files/figure-html/essential-supremum-norm-r-3.png)](measures-lp-spaces_files/figure-html/essential-supremum-norm-r-3.png "Figure 3: The function in Example 5: f(s) = s except f(0) = 5. The supremum is 5, reached only at the single point s = 0, which has measure zero, so the essential supremum norm is the dashed height 1.")
>
> ## Python
>
> [![Plot of a function on x from 0 to 1. A solid blue diagonal line rises from an open circle at the origin to the point 1 at x of 1. A single vermilion filled point sits far above, at the value 5 at x of 0. A dashed horizontal line at height 1 marks the essential supremum.](measures-lp-spaces_files/figure-html/essential-supremum-norm-python-1.png)](measures-lp-spaces_files/figure-html/essential-supremum-norm-python-1.png "Figure 3: The function in Example 5: f(s) = s except f(0) = 5. The supremum is 5, reached only at the single point s = 0, which has measure zero, so the essential supremum norm is the dashed height 1.")
>
> Figure 3: The [function](https://morrison-lab.github.io/mcs/functions.html#def-function) in [Example 5](#exm-essential-supremum-norm): $f(s) = s$ except $f(0) = 5$. The [supremum](algebra-convexity.llms.md#def-supremum) is $5$, reached only at the single point $s = 0$, which has [measure zero](measures-measure-spaces.llms.md#def-measure-zero), so the [essential supremum norm](#def-essential-supremum-norm) is the dashed height $1$.

> **NOTE:**
>
> **Example 6 (Total exposure and peak concentration of a drug)** The [`Theoph`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/Theoph.html) data in R hold the concentration of the drug theophylline in the blood of 12 people, in milligrams per liter. Let $S = [0, 24]$ be the first 24 hours after the dose, with the [Lebesgue measure](measures-measure-spaces.llms.md#def-lebesgue-measure) $\mu$. Let $f(t)$ be the concentration in the first person at hour $t$, and let $g(t)$ be the concentration in the fifth person. Between samples, we join the measured values by [line segments](algebra-convexity.llms.md#def-line-segment).
>
> - **Total exposure:** neither [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) is ever negative, so its $L^1$ norm is the area under its curve, in milligram-hours per liter:
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert f\right\rVert\mathclose{}_1 &\approx 148 \\
>   \mathopen{}\left\lVert g\right\rVert\mathclose{}_1 &\approx 121
>   \end{aligned}
>   \tag{1}$$
>
> - **Peak:** the curve of $f$ has no jumps. So for each $C$ less than the highest value of $f$, the times with $f(t) > C$ include an [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) of positive [measure](measures-measure-spaces.llms.md#def-measure). The $L^\infty$ norm of $f$ is therefore its highest value, and the same holds for $g$:
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert f\right\rVert\mathclose{}_\infty &= 10.5 \\
>   \mathopen{}\left\lVert g\right\rVert\mathclose{}_\infty &= 11.4
>   \end{aligned}
>   \tag{2}$$
>
> The two norms put the two people in opposite orders. The first person had the larger total exposure, and the fifth person had the higher peak. [Figure 4](#fig-lp-norms-theophylline) shows both curves.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > curves <- datasets::Theoph |>
> >   tibble::as_tibble() |>
> >   dplyr::filter(Subject %in% c("1", "5")) |>
> >   dplyr::mutate(
> >     person = dplyr::if_else(
> >       condition = Subject == "1",
> >       true = "First person",
> >       false = "Fifth person"
> >     ),
> >     person = factor(
> >       x = person,
> >       levels = c("First person", "Fifth person")
> >     )
> >   )
> > peaks <- curves |>
> >   dplyr::summarize(
> >     peak = max(conc),
> >     .by = person
> >   )
> > # Cut the last sample's hour off at 24, where the integrals end
> > hour_limits <- c(0, 24)
> > conc_limits <- c(0, 12)
> > # Room between the 24 of one panel and the 0 of the next
> > panel_gap <- grid::unit(1.5, units = "lines")
> > # One tick every six hours, because the day has 24
> > hour_ticks <- seq(0, 24, by = 6)
> > hour_label <- "Hours since the dose"
> > conc_label <- "Concentration (mg/L)"
> >
> > curves |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = Time) +
> >   ggplot2::geom_area(
> >     ggplot2::aes(y = conc),
> >     fill = "lightblue"
> >   ) +
> >   ggplot2::geom_line(
> >     ggplot2::aes(y = conc),
> >     colour = "#0072B2"
> >   ) +
> >   ggplot2::geom_hline(
> >     ggplot2::aes(yintercept = peak),
> >     data = peaks,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::facet_wrap("person") +
> >   ggplot2::scale_x_continuous(
> >     breaks = hour_ticks # check-unexplained-choices: allow
> >   ) +
> >   ggplot2::coord_cartesian(
> >     xlim = hour_limits,
> >     ylim = conc_limits,
> >     expand = FALSE
> >   ) +
> >   ggplot2::labs(
> >     x = hour_label,
> >     y = conc_label
> >   ) +
> >   ggplot2::theme(panel.spacing.x = panel_gap)
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > # R's Theoph data for the first and the fifth person
> > first_hours = [
> >     0.00, 0.25, 0.57, 1.12, 2.02, 3.82,
> >     5.10, 7.03, 9.05, 12.12, 24.37,
> > ]
> > first_concs = [
> >     0.74, 2.84, 6.57, 10.50, 9.66, 8.58,
> >     8.36, 7.47, 6.89, 5.94, 3.28,
> > ]
> > fifth_hours = [
> >     0.00, 0.30, 0.52, 1.00, 2.02, 3.50,
> >     5.02, 7.02, 9.10, 12.00, 24.35,
> > ]
> > fifth_concs = [
> >     0.00, 2.02, 5.63, 11.40, 9.33, 8.74,
> >     7.56, 7.09, 5.90, 4.37, 1.57,
> > ]
> >
> > fig, axes = plt.subplots(
> >     1, 2, figsize=(7, 3.8), sharey=True, layout="constrained"
> > )
> > panels = [
> >     ("First person", first_hours, first_concs),
> >     ("Fifth person", fifth_hours, fifth_concs),
> > ]
> > for ax, panel in zip(axes, panels, strict=True):
> >     name, hours, concs = panel
> >     peak = max(concs)
> >     shading = ax.fill_between(hours, concs, color="lightblue")
> >     curve = ax.plot(hours, concs, color="#0072B2")
> >     peak_line = ax.axhline(peak, linestyle="dashed", color="black")
> >     limits = ax.set_xlim(0, 24)
> >     # One tick every six hours, because the day has 24
> >     ticks = ax.set_xticks([0, 6, 12, 18, 24])
> >     panel_title = ax.set_title(name)
> >     x_title = ax.set_xlabel("Hours since the dose")
> > y_title = axes[0].set_ylabel("Concentration (mg/L)")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two panels, one for each person, with the area under each concentration curve shaded and a dashed line at its peak. Both curves rise within about an hour of the dose and then fall until hour 24. The first person's curve peaks at 10.5 and falls slowly, to 3.4 at hour 24. The fifth person's curve peaks at 11.4 and falls faster, to 1.6 at hour 24.](measures-lp-spaces_files/figure-html/lp-norms-theophylline-r-1.png)](measures-lp-spaces_files/figure-html/lp-norms-theophylline-r-1.png "Figure 4: Theophylline concentrations in two people. Each shaded area is an L^1 norm, and each dashed line is at the height of an L^\infty norm.")
> >
> > ## Python
> >
> > [![Two panels, one for each person, with the area under each concentration curve shaded and a dashed line at its peak. Both curves rise within about an hour of the dose and then fall until hour 24. The first person's curve peaks at 10.5 and falls slowly, to 3.4 at hour 24. The fifth person's curve peaks at 11.4 and falls faster, to 1.6 at hour 24.](measures-lp-spaces_files/figure-html/lp-norms-theophylline-python-1.png)](measures-lp-spaces_files/figure-html/lp-norms-theophylline-python-1.png "Figure 4: Theophylline concentrations in two people. Each shaded area is an L^1 norm, and each dashed line is at the height of an L^\infty norm.")
> >
> > Figure 4: Theophylline concentrations in two people. Each shaded area is an $L^1$ norm, and each dashed line is at the height of an $L^\infty$ norm.

> **NOTE:**
>
> **Definition 6 (**$\mathcal{L}^\infty$ space ($\mathcal{L}^\infty(S, \mathcal{S}, \mu)$)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). The $\mathcal{L}^\infty$ space $\mathcal{L}^\infty(S, \mathcal{S}, \mu)$ is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of all [measurable functions](measures-integrals.llms.md#def-measurable-function) $f : S \to \mathbb{R}$ whose [essential supremum norm](#def-essential-supremum-norm) is less than $\infty$: $\mathopen{}\left\lVert f\right\rVert\mathclose{}_\infty < \infty$.

> **NOTE:**
>
> **Example 7 (Bounded and unbounded functions)** Let $S = (0, 1)$ with the [Lebesgue measure](measures-measure-spaces.llms.md#def-lebesgue-measure) $\mu$. The [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f(s) = s$ has $\mathopen{}\left\lVert f\right\rVert\mathclose{}_\infty = 1 < \infty$, so $f \in \mathcal{L}^\infty(S, \mathcal{S}, \mu)$ by [Definition 6](#def-linf-function-space). The function $g(s) = 1/s$ exceeds every $C$ on the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) $(0, 1/C)$ of positive [measure](measures-measure-spaces.llms.md#def-measure), so $\mathopen{}\left\lVert g\right\rVert\mathclose{}_\infty = \infty$ and $g \notin \mathcal{L}^\infty(S, \mathcal{S}, \mu)$.
>
> [Figure 5](#fig-linf-function-space) draws $f$ and $g$, and marks the set for $C = 4$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > lif_s_pf <- seq(0.01, 1, length.out = 400)
> > lif_inv_pf <- 1 / lif_s_pf
> > lif_f_pf <- tibble::tibble(
> >   s = lif_s_pf,
> >   y = lif_s_pf,
> >   curve = "f(s) = s"
> > )
> > lif_g_pf <- tibble::tibble(
> >   s = lif_s_pf,
> >   y = lif_inv_pf,
> >   curve = "g(s) = 1/s"
> > )
> > lif_curves_pf <- dplyr::bind_rows(lif_f_pf, lif_g_pf)
> > lif_bound_pf <- 4
> > lif_end_pf <- 1 / lif_bound_pf
> > lif_colours_pf <- c("#0072B2", "#D55E00")
> > lif_types_pf <- c("solid", "dotdash")
> > lif_ylim_pf <- c(0, 10)
> > lif_aes_pf <- ggplot2::aes(
> >   x = s,
> >   y = y,
> >   colour = curve,
> >   linetype = curve
> > )
> > lif_x_label <- "Point, s"
> > lif_y_label <- "Value of the function"
> > lif_curve_label <- "Function"
> > lif_curves_pf |>
> >   ggplot2::ggplot() +
> >   lif_aes_pf +
> >   ggplot2::geom_hline(
> >     yintercept = lif_bound_pf,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::annotate(
> >     "segment",
> >     x = 0,
> >     xend = lif_end_pf,
> >     y = 0,
> >     yend = 0,
> >     linewidth = 2
> >   ) +
> >   ggplot2::scale_colour_manual(values = lif_colours_pf) +
> >   ggplot2::scale_linetype_manual(values = lif_types_pf) +
> >   ggplot2::coord_cartesian(ylim = lif_ylim_pf) +
> >   ggplot2::labs(
> >     x = lif_x_label,
> >     y = lif_y_label,
> >     colour = lif_curve_label,
> >     linetype = lif_curve_label
> >   ) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > lif_s_pf = np.linspace(0.01, 1, 400)
> > lif_bound_pf = 4
> > lif_end_pf = 1 / lif_bound_pf
> > fig, ax = plt.subplots(figsize=(5, 3.5), layout="constrained")
> > ax.axhline(lif_bound_pf, linestyle="dashed", color="black")
> > ax.plot(lif_s_pf, lif_s_pf, color="#0072B2", label="f(s) = s")
> > ax.plot(lif_s_pf, 1 / lif_s_pf, color="#D55E00", linestyle="dashdot",
> >         label="g(s) = 1/s")
> > ax.plot([0, lif_end_pf], [0, 0], color="black", linewidth=5,
> >         solid_capstyle="butt")
> > ax.set_xlabel("Point, s")
> > ax.set_ylabel("Value of the function")
> > ax.set_ylim(0, 10)
> > #> (0.0, 10.0)
> > fig.legend(title="Function", loc="outside lower center", ncols=2)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two curves for s from 0 to 1, with the vertical axis cut off at 10. The blue line f(s) = s rises from 0 to 1. The vermilion dot-dashed curve g(s) = 1/s falls from the top of the plot to 1 at s of 1. A dashed horizontal line at height 4 crosses g at s of 0.25, and a thick black bar on the horizontal axis marks the values of s from 0 to 0.25.](measures-lp-spaces_files/figure-html/linf-function-space-r-1.png)](measures-lp-spaces_files/figure-html/linf-function-space-r-1.png "Figure 5: Two functions on the numbers between 0 and 1, from Example 7. Only the solid line has bounded values, which stay below 1. The dashed line is at height 4, and the thick segment marks the inputs where the dot-dashed curve is above it. That segment has positive measure. A higher dashed line gives a shorter segment, still of positive measure. The plot cuts the dot-dashed curve off at height 10.")
> >
> > ## Python
> >
> > [![Two curves for s from 0 to 1, with the vertical axis cut off at 10. The blue line f(s) = s rises from 0 to 1. The vermilion dot-dashed curve g(s) = 1/s falls from the top of the plot to 1 at s of 1. A dashed horizontal line at height 4 crosses g at s of 0.25, and a thick black bar on the horizontal axis marks the values of s from 0 to 0.25.](measures-lp-spaces_files/figure-html/linf-function-space-python-1.png)](measures-lp-spaces_files/figure-html/linf-function-space-python-1.png "Figure 5: Two functions on the numbers between 0 and 1, from Example 7. Only the solid line has bounded values, which stay below 1. The dashed line is at height 4, and the thick segment marks the inputs where the dot-dashed curve is above it. That segment has positive measure. A higher dashed line gives a shorter segment, still of positive measure. The plot cuts the dot-dashed curve off at height 10.")
> >
> > Figure 5: Two [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) on the numbers between $0$ and $1$, from [Example 7](#exm-linf-function-space). Only the solid line has [bounded](algebra-convexity.llms.md#def-bounded) values, which stay below $1$. The dashed line is at height $4$, and the thick segment marks the inputs where the dot-dashed curve is above it. That segment has positive [measure](measures-measure-spaces.llms.md#def-measure). A higher dashed line gives a shorter segment, still of positive measure. The plot cuts the dot-dashed curve off at height $10$.

> **NOTE:**
>
> **Definition 7 (**$L^\infty$ space ($L^\infty(S, \mathcal{S}, \mu)$, $L^\infty(\mu)$)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). For each $f$ in the $\mathcal{L}^\infty$ space, let $[f]$ be the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of all [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) in $\mathcal{L}^\infty(S, \mathcal{S}, \mu)$ that are [equal almost everywhere](#def-equal-almost-everywhere) to $f$. The $L^\infty$ space $L^\infty(S, \mathcal{S}, \mu)$ (or simply $L^\infty(\mu)$) is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of all such [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) $[f]$, with the [norm](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#def-norm) $\mathopen{}\left\lVert[f]\right\rVert\mathclose{}_\infty \stackrel{\text{def}}{=}\mathopen{}\left\lVert f\right\rVert\mathclose{}_\infty$ ([essential supremum norm](#def-essential-supremum-norm)).

> **NOTE:**
>
> **Example 8 (Bounded functions equal almost everywhere)** Let $f$ be the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) in [Example 5](#exm-essential-supremum-norm) and $h(s) = s$ on $[0, 1]$. Then $f = h$ almost everywhere ([Definition 3](#def-equal-almost-everywhere)), so $[f] = [h]$ in $L^\infty(\mu)$, and $\mathopen{}\left\lVert[f]\right\rVert\mathclose{}_\infty = \mathopen{}\left\lVert h\right\rVert\mathclose{}_\infty = 1$.

# 3 Inequalities and applications

> **NOTE:**
>
> **Theorem 1 (Holder’s inequality)** Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space), and let $p, q \in [1, \infty]$ be conjugate exponents satisfying $\frac{1}{p} + \frac{1}{q} = 1$ (with the convention that $q = \infty$ when $p = 1$, and $q = 1$ when $p = \infty$). If $f \in L^p(\mu)$ and $g \in L^q(\mu)$ ([Definition 4](#def-lp-space)), then their product $f g$ is [absolutely integrable](measures-integrals.llms.md#def-absolutely-integrable) ($f g \in L^1(\mu)$) and satisfies:
>
> $$\mathopen{}\left\lVert f g\right\rVert\mathclose{}_1 = \int_S \mathopen{}\left|f g\right|\mathclose{} \, d\mu\le \mathopen{}\left\lVert f\right\rVert\mathclose{}_p\,\mathopen{}\left\lVert g\right\rVert\mathclose{}_q.$$
>
> When
>
> $$\begin{aligned}
> p &= q \\
> &= 2,
> \end{aligned}$$
>
> this inequality is the Cauchy-Schwarz inequality for integrals.

> **NOTE:**
>
> **Theorem 2 (Minkowski’s inequality (**$L^p$ triangle inequality)) Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space) and let $1 \le p \le \infty$. For any functions $f, g \in L^p(\mu)$ ([Definition 4](#def-lp-space)), their sum $f + g$ is in $L^p(\mu)$ and satisfies:
>
> $$\mathopen{}\left\lVert f + g\right\rVert\mathclose{}_p \le \mathopen{}\left\lVert f\right\rVert\mathclose{}_p + \mathopen{}\left\lVert g\right\rVert\mathclose{}_p.$$
>
> Together with absolute homogeneity $\mathopen{}\left\lVert c f\right\rVert\mathclose{}_p = \mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left\lVert f\right\rVert\mathclose{}_p$ and definiteness, Minkowski’s [inequality](https://morrison-lab.github.io/mcs/proof-writing.html#def-inequality) establishes that $L^p(\mu)$ satisfies all axioms of a [normed vector space](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#def-norm).

> **NOTE:**
>
> **Example 9 (Applying Holder’s inequality to finite sums and expectations)**
>
> 1.  **Finite vectors (Cauchy-Schwarz and taxicab bounds)**: Equipping a finite set with the [counting measure](measures-measure-spaces.llms.md#def-counting-measure), Holder’s inequality for conjugate exponents $p, q$ gives: $$\sum_{i=1}^n\mathopen{}\left|x_i y_i\right|\mathclose{} \le \mathopen{}\left(\sum_{i=1}^n\mathopen{}\left|x_i\right|\mathclose{}^p\right)\mathclose{}^{1/p} \mathopen{}\left(\sum_{i=1}^n\mathopen{}\left|y_i\right|\mathclose{}^q\right)\mathclose{}^{1/q}.$$ Setting $p = 1$, $q = \infty$ gives $\sum_{i=1}^n\mathopen{}\left|x_i y_i\right|\mathclose{} \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_1\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_\infty$. Setting
>
>     $$\begin{aligned}
>     p &= q \\
>     &= 2
>     \end{aligned}$$
>
>     gives the standard vector [Cauchy-Schwarz inequality](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#thm-cauchy-schwarz).
>
> 2.  **Covariance bound for random variables**: On a probability space with measure $\mathbb{P}$ ([Definition 12 in Measures and Probability Measures](measures-measure-spaces.llms.md#def-probability-measure)), taking
>
>     $$\begin{aligned}
>     p &= q \\
>     &= 2
>     \end{aligned}$$
>
>     gives ${\mathbb{E}\mathopen{}\left[\mathopen{}\left|X Y\right|\mathclose{}\right]\mathclose{}} \le \sqrt{{\mathbb{E}\mathopen{}\left[X^2\right]\mathclose{}}}\,\sqrt{{\mathbb{E}\mathopen{}\left[Y^2\right]\mathclose{}}}$, guaranteeing that the covariance between any two square-integrable random variables is finite.

> **NOTE:**
>
> *Remark 2* ($L^p$ spaces and norms in probability and machine learning). In probability, statistics, and machine learning, $L^p$ spaces structure the geometry of random variables, estimators, and loss functions:
>
> 1.  **Random variables, moments, and inclusion of** $L^p$ spaces: When $\mu= \mathbb{P}$ is a probability measure ([Definition 12 in Measures and Probability Measures](measures-measure-spaces.llms.md#def-probability-measure)) with total measure ${\mathbb{P}\mathopen{}\left(S\right)\mathclose{}} = 1$, an $L^p$ function is a random variable $X$ with finite $p$-th moment: $$\mathopen{}\left\lVert X\right\rVert\mathclose{}_p = \mathopen{}\left({\mathbb{E}\mathopen{}\left[\mathopen{}\left|X\right|\mathclose{}^p\right]\mathclose{}}\right)\mathclose{}^{1/p}.$$ By [Jensen’s inequality](algebra-convexity.llms.md#thm-jensen), if $1 \le p \le q \le \infty$, then $\mathopen{}\left\lVert X\right\rVert\mathclose{}_p \le \mathopen{}\left\lVert X\right\rVert\mathclose{}_q$, so $L^q(P) \subseteq L^p(P)$. For instance, every random variable with finite variance ($X \in L^2$) has finite expectation ($X \in L^1$).
>
> 2.  **The unique Hilbert space** $L^2$ and conditional expectation: Among all $L^p$ spaces, only $L^2(\mu)$ is an [inner product space](https://morrison-lab.github.io/lads/linear-algebra-inner-products.html#def-inner-product-space), equipped with the inner product ${\mathopen{}\left\langle f, g\right\rangle\mathclose{}} \stackrel{\text{def}}{=}\int_S f g \, d\mu$ (all other $L^p$ spaces fail the parallelogram law). The completeness of $L^2$ makes it a Hilbert space. In regression, the conditional expectation ${{\mathbb{E}\mathopen{}\left[Y \mid X\right]\mathclose{}}}$ is the [orthogonal projection](https://morrison-lab.github.io/lads/linear-algebra-projections.html#def-orthogonal-projection) of $Y\in L^2$ onto the closed [subspace](https://morrison-lab.github.io/lads/linear-algebra-subspaces.html#def-subspace) of $L^2$ functions [measurable](measures-integrals.llms.md#def-measurable-function) with respect to $X$, minimizing the [population mean squared error](https://morrison-lab.github.io/pds/loss-risk.html#def-squared-error-risk) (pMSE) $\mathopen{}\left\lVert Y- g(X)\right\rVert\mathclose{}_2^2$.
>
> 3.  **Loss functions, estimation, and robustness**: The choice of $p$ in $L^p$ norms defines loss functions for optimization and regression:
>
>     - $L^2$ loss (population mean squared error (pMSE), or sample mean squared error (sMSE) on a sample): penalizes large errors quadratically, yielding the conditional mean; sensitive to outliers.
>     - $L^1$ loss (population mean absolute error (pMAE), or sample mean absolute error (sMAE) on a sample): penalizes errors linearly, yielding the conditional median; robust to heavy tails and outliers.
>     - $L^\infty$ loss (Chebyshev criterion): minimizes the worst-case maximum error across all instances.

# Definitions on this page

- [Definition 1 (](#def-lp-norm)$L^p$ norm ($p$-norm of a function))
- [Definition 2 (](#def-lp-function-space)$\mathcal{L}^p$ space ($\mathcal{L}^p(S, \mathcal{S}, \mu)$))
- [Definition 3 (Equal almost everywhere (](#def-equal-almost-everywhere)$f = g$ $\mu$-a.e.))
- [Definition 4 (](#def-lp-space)$L^p$ space ($L^p(S, \mathcal{S}, \mu)$, $L^p(\mu)$))
- [Definition 5 (Essential supremum norm (](#def-essential-supremum-norm)$L^\infty$ norm))
- [Definition 6 (](#def-linf-function-space)$\mathcal{L}^\infty$ space ($\mathcal{L}^\infty(S, \mathcal{S}, \mu)$))
- [Definition 7 (](#def-linf-space)$L^\infty$ space ($L^\infty(S, \mathcal{S}, \mu)$, $L^\infty(\mu)$))

Back to top
