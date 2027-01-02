# Comparing Sums with Integrals

Code

Published

Last modified: 2027-01-02 02:34:50 (PST)

# 1 Bounds on a sum

> **NOTE:**
>
> **Lemma 1 (An integral is between two sums of values when the function never goes up)** Let $n$ be an [integer](https://morrison-lab.github.io/mcs/chapters/sets.html#def-integers) that is at least two, $n \ge 2$. Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[1, n]$ and never goes up. The [sum](algebra-sums.llms.md#def-summation) of its values without the first one is at most its [integral](calculus-integration.llms.md#def-riemann-integral):
>
> $$\sum_{k=2}^{n} {g\mathopen{}\left(k\right)\mathclose{}} \le \int_1^n {g\mathopen{}\left(x\right)\mathclose{}} \, dx
> \tag{1}$$
>
> The integral is at most the sum without the last value:
>
> $$\int_1^n {g\mathopen{}\left(x\right)\mathclose{}} \, dx \le \sum_{k=1}^{n-1} {g\mathopen{}\left(k\right)\mathclose{}}
> \tag{2}$$

> **NOTE:**
>
> *Proof*. Split $[1, n]$ into the [intervals](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-closed-interval) from $k$ to $k + 1$. On each one, $g$ is at least its value at the right end and at most its value at the left end. The interval is $1$ wide. So the [integral](calculus-integration.llms.md#def-riemann-integral) over it is at least ${g\mathopen{}\left(k + 1\right)\mathclose{}}$ and at most ${g\mathopen{}\left(k\right)\mathclose{}}$. Adding these [bounds](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-bound) for $k = 1, \ldots, n - 1$ gives the two [sums](algebra-sums.llms.md#def-summation).

> **NOTE:**
>
> **Example 1 (The size of the first million terms of the harmonic series)** Let ${g\mathopen{}\left(x\right)\mathclose{}} = \frac{1}{x}$. Its [antiderivative](calculus-integration.llms.md#thm-integral-rules) is the [logarithm](algebra-exponentials.llms.md#def-natural-log). So [the integral](calculus-ftc.llms.md#thm-ftc-part2) is
>
> $$\int_1^n \frac{1}{x} \, dx = {\operatorname{log}\mathopen{}\left\{n\right\}\mathclose{}}.
> \tag{3}$$
>
> Let $s_n$ be the [partial sum](algebra-polynomials.llms.md#def-partial-sum) $1 + \frac{1}{2} + \cdots + \frac{1}{n}$. [Lemma 1](#lem-sum-integral-bounds) says that $s_n$ without its first term is at most ${\operatorname{log}\mathopen{}\left\{n\right\}\mathclose{}}$:
>
> $$s_n \le 1 + {\operatorname{log}\mathopen{}\left\{n\right\}\mathclose{}}
> \tag{4}$$
>
> It also says that $s_n$ without its last term is at least ${\operatorname{log}\mathopen{}\left\{n\right\}\mathclose{}}$:
>
> $$s_n > {\operatorname{log}\mathopen{}\left\{n\right\}\mathclose{}}
> \tag{5}$$
>
> For a million terms, ${\operatorname{log}\mathopen{}\left\{n\right\}\mathclose{}}$ is about $13.8$. So the [harmonic series](algebra-series.llms.md#exm-harmonic-series) adds up to between $13.8$ and $14.9$ after a million terms. [Figure 1](#fig-sum-integral) shows both [bounds](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-bound) for eight terms.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > panel_names <- c("Terms 1 to 7", "Terms 2 to 8")
> > left_ends <- 1:7
> > panel_rows <- tibble::tibble(
> >   panel = panel_names,
> >   shift = 0:1
> > )
> > bar_rows <- tibble::tibble(left = left_ends) |>
> >   dplyr::cross_join(panel_rows) |>
> >   dplyr::mutate(
> >     right = left + 1,
> >     height = 1 / (left + shift)
> >   ) |>
> >   labelled::set_variable_labels(height = "Height")
> > x_grid <- seq(
> >   1,
> >   8,
> >   by = 0.05
> > )
> > curve_rows <- tibble::tibble(x = x_grid) |>
> >   dplyr::mutate(height = 1 / x) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "Height"
> >   )
> > curve_rows |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = height
> >   ) +
> >   ggplot2::geom_rect(
> >     data = bar_rows,
> >     mapping = ggplot2::aes(
> >       xmin = left,
> >       xmax = right,
> >       ymin = 0,
> >       ymax = height
> >     ),
> >     inherit.aes = FALSE,
> >     fill = "#56B4E9",
> >     colour = "white"
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::facet_wrap("panel")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > left_ends = range(1, 8)
> > x_grid = [1 + step / 20 for step in range(141)]
> > curve = [1 / x for x in x_grid]
> > panels = {"Terms 1 to 7": 0, "Terms 2 to 8": 1}
> >
> > fig, axes = plt.subplots(
> >     1, 2, figsize=(7, 3.5), sharey=True, layout="constrained"
> > )
> > named_shifts = panels.items()
> > for ax, (name, shift) in zip(axes, named_shifts, strict=True):
> >     heights = [1 / (left + shift) for left in left_ends]
> >     ax.bar(
> >         left_ends,
> >         heights,
> >         width=1,
> >         align="edge",
> >         color="#56B4E9",
> >         edgecolor="white",
> >     )
> >     ax.plot(x_grid, curve, color="black")
> >     ax.set_title(name)
> >     ax.set_xlabel("Value of x")
> > axes[0].set_ylabel("Height")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two panels with the curve 1 over x from 1 to 8 and seven bars of width 1. In the first panel each bar takes the height of the curve at its left end and sticks out above it. In the second each bar takes the height at its right end and stays below the curve.](calculus-integral-test_files/figure-html/sum-integral-r-1.png)](calculus-integral-test_files/figure-html/sum-integral-r-1.png "Figure 1: The curve \frac{1}{x}, and bars whose areas are terms of the harmonic series. The first seven terms cover the area under the curve from 1 to 8. Terms two to eight fit inside that area.")
> >
> > ## Python
> >
> > [![Two panels with the curve 1 over x from 1 to 8 and seven bars of width 1. In the first panel each bar takes the height of the curve at its left end and sticks out above it. In the second each bar takes the height at its right end and stays below the curve.](calculus-integral-test_files/figure-html/sum-integral-python-1.png)](calculus-integral-test_files/figure-html/sum-integral-python-1.png "Figure 1: The curve \frac{1}{x}, and bars whose areas are terms of the harmonic series. The first seven terms cover the area under the curve from 1 to 8. Terms two to eight fit inside that area.")
> >
> > Figure 1: The curve $\frac{1}{x}$, and bars whose areas are terms of the [harmonic series](algebra-series.llms.md#exm-harmonic-series). The first seven terms cover the area under the curve from $1$ to $8$. Terms two to eight fit inside that area.

# 2 Integral test

> **NOTE:**
>
> **Theorem 1 (Integral test: a series of non-increasing values converges exactly when the integrals stay bounded)** Let $g$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[1, n]$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $n$, is never negative, and never goes up. Then the [series](algebra-polynomials.llms.md#def-infinite-sum) of the values ${g\mathopen{}\left(1\right)\mathclose{}}, {g\mathopen{}\left(2\right)\mathclose{}}, \ldots$ [converges](algebra-series.llms.md#def-convergent-series) [if and only if](https://morrison-lab.github.io/mcs/chapters/propositional-logic.html#def-iff) the [integrals](calculus-integration.llms.md#def-riemann-integral) from $1$ to $n$ have one [upper bound](algebra-convexity.llms.md#def-upper-bound) $M$ for every $n$ [\[1\]](#ref-wikipedia_integral_test):
>
> $$\int_1^n {g\mathopen{}\left(x\right)\mathclose{}} \, dx \le M \quad \text{for every } n
> \tag{6}$$

> **NOTE:**
>
> *Proof*. Let $s_n$ be the [partial sums](algebra-polynomials.llms.md#def-partial-sum) of the values. No value is negative, so [the partial sums never go down](algebra-polynomials.llms.md#lem-nonneg-series).
>
> Suppose that the [integrals](calculus-integration.llms.md#def-riemann-integral) have the [upper bound](algebra-convexity.llms.md#def-upper-bound) $M$. [The sum without its first value is at most the integral](#lem-sum-integral-bounds). So every $s_n$ with $n \ge 2$ is at most ${g\mathopen{}\left(1\right)\mathclose{}} + M$. So [the partial sums converge](algebra-sequences.llms.md#thm-monotone-convergence).
>
> Now suppose that the [series](algebra-polynomials.llms.md#def-infinite-sum) [converges](algebra-series.llms.md#def-convergent-series), and let $M$ be its [sum](algebra-polynomials.llms.md#def-infinite-sum). [The integral is at most the sum without its last value](#lem-sum-integral-bounds). That partial sum is at most $M$. So $M$ is an upper bound of the integrals with $n \ge 2$. The integral from $1$ to $1$ is zero, and $M$ is not negative.

> **NOTE:**
>
> **Example 2 (The sum of the reciprocals of a power)** Let $p > 0$. Let ${g\mathopen{}\left(x\right)\mathclose{}} = x^{-p}$. When $p = 1$, the [series](algebra-polynomials.llms.md#def-infinite-sum) of the values is the [harmonic series](algebra-series.llms.md#exm-harmonic-series), which [diverges](algebra-polynomials.llms.md#def-divergent-sequence). For any other $p$, [an antiderivative](calculus-integration.llms.md#thm-integral-rules) gives
>
> $$\int_1^n x^{-p} \, dx = \frac{1 - n^{1 - p}}{p - 1}.
> \tag{7}$$
>
> - **The [exponent](algebra-basics.llms.md#def-power-exponent) is more than** $1$: the [integrals](calculus-integration.llms.md#def-riemann-integral) are all less than $\frac{1}{p - 1}$. So [the series converges](#thm-integral-test).
> - **The exponent is less than** $1$: $n^{1 - p}$ grows [without bound](algebra-polynomials.llms.md#def-diverges-to-infinity), and so do the integrals. So [the series diverges](#thm-integral-test).
>
> The [series of reciprocal squares](algebra-sequences.llms.md#exm-monotone-convergence) has $p = 2$, and it converges. [Figure 2](#fig-p-series) shows one series on each side of $p = 1$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > exponent_values <- c(0.75, 1, 1.5)
> > exponent_rows <- tibble::tibble(exponent = exponent_values)
> > power_sums <- tibble::tibble(index = 1:100) |>
> >   dplyr::cross_join(exponent_rows) |>
> >   dplyr::mutate(
> >     partial_sum = cumsum(index^(-exponent)),
> >     .by = exponent
> >   ) |>
> >   dplyr::mutate(exponent = factor(exponent)) |>
> >   labelled::set_variable_labels(
> >     index = "Number of terms, n",
> >     partial_sum = "Partial sum",
> >     exponent = "Exponent, p"
> >   )
> > line_colours <- c("#CC3377", "black", "#0072B2")
> > power_sums |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = partial_sum,
> >     colour = exponent,
> >     linetype = exponent
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::scale_colour_manual(values = line_colours) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import itertools
> >
> > import matplotlib.pyplot as plt
> >
> > term_numbers = range(1, 101)
> > exponent_styles = {
> >     0.75: ("-", "#CC3377"),
> >     1: (":", "black"),
> >     1.5: ("--", "#0072B2"),
> > }
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > for exponent, (line_style, colour) in exponent_styles.items():
> >     terms = [i**-exponent for i in term_numbers]
> >     running_sums = itertools.accumulate(terms)
> >     partial_sums = list(running_sums)
> >     ax.plot(
> >         term_numbers,
> >         partial_sums,
> >         linestyle=line_style,
> >         color=colour,
> >         label=exponent,
> >     )
> > ax.set_xlabel("Number of terms, n")
> > ax.set_ylabel("Partial sum")
> > fig.legend(loc="outside lower center", ncols=3, title="Exponent, p")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Three lines over 1 to 100 terms. With exponent 0.75 the sums climb past 9. With exponent 1 they climb slowly to 5.2. With exponent 1.5 they level off near 2.4.](calculus-integral-test_files/figure-html/p-series-r-3.png)](calculus-integral-test_files/figure-html/p-series-r-3.png "Figure 2: The first hundred partial sums of \sum_{i=1}^{\infty} i^{-p} for three values of p. Only the series with p = 1.5 converges.")
> >
> > ## Python
> >
> > [![Three lines over 1 to 100 terms. With exponent 0.75 the sums climb past 9. With exponent 1 they climb slowly to 5.2. With exponent 1.5 they level off near 2.4.](calculus-integral-test_files/figure-html/p-series-python-1.png)](calculus-integral-test_files/figure-html/p-series-python-1.png "Figure 2: The first hundred partial sums of \sum_{i=1}^{\infty} i^{-p} for three values of p. Only the series with p = 1.5 converges.")
> >
> > Figure 2: The first hundred [partial sums](algebra-polynomials.llms.md#def-partial-sum) of $\sum_{i=1}^{\infty} i^{-p}$ for three values of $p$. Only the [series](algebra-polynomials.llms.md#def-infinite-sum) with $p = 1.5$ [converges](algebra-series.llms.md#def-convergent-series).

Back to top

## References

\[1\]

Wikipedia contributors, “Integral test for convergence — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Integral_test_for_convergence>
