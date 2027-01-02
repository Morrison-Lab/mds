# Power Series

Code

Published

Last modified: 2027-01-01 17:40:39 (PST)

# 1 Sums of powers

> **NOTE:**
>
> **Definition 1 (Power series)** Let $c_0, c_1, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers), and let $x$ be a real number. A **power series** in $x$ is a [series](algebra-polynomials.llms.md#def-infinite-sum) whose terms are the [powers](algebra-basics.llms.md#def-power) of $x$ times the numbers $c_k$ [\[1\]](#ref-wikipedia_power_series), [\[2\]](#ref-wiktionary_power_series):
>
> $$f(x) \stackrel{\text{def}}{=}\sum_{k=0}^{\infty} c_k x^k
> \tag{1}$$
>
> The numbers $c_k$ are its [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient), as in a [polynomial](algebra-polynomials.llms.md#def-polynomial).

> **NOTE:**
>
> **Example 1 (Polynomials that grow without end)** Let every [coefficient](algebra-polynomials.llms.md#def-polynomial-coefficient) be $1$. Then the [power series](#def-power-series) is
>
> $$\sum_{k=0}^{\infty} x^k = 1 + x + x^2 + x^3 + \cdots
> \tag{2}$$
>
> Its [partial sums](algebra-polynomials.llms.md#def-partial-sum) are [polynomials](algebra-polynomials.llms.md#def-polynomial): $1$, then $1 + x$, then $1 + x + x^2$, and so on. [Figure 1](#fig-geometric-polynomials) shows three of them. Between $-1$ and $1$ they close in on one curve. To the left of $-1$ they move apart.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_grid <- seq(
> >   -1.2,
> >   0.8,
> >   by = 0.01
> > )
> > count_rows <- tibble::tribble(
> >   ~terms, ~curve,
> >   2, "2 terms",
> >   4, "4 terms",
> >   8, "8 terms"
> > )
> > polynomial_rows <- tibble::tibble(x = x_grid) |>
> >   dplyr::cross_join(count_rows) |>
> >   dplyr::mutate(height = (1 - x^terms) / (1 - x))
> > limit_rows <- tibble::tibble(x = x_grid) |>
> >   dplyr::filter(x > -1) |>
> >   dplyr::mutate(
> >     height = 1 / (1 - x),
> >     curve = "limit"
> >   )
> > curve_colours <- c("#E69F00", "#0072B2", "#CC3377", "black")
> > curve_types <- c("dotted", "dashed", "dotdash", "solid")
> > polynomial_rows |>
> >   dplyr::bind_rows(limit_rows) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "Sum",
> >     curve = "Curve"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = height,
> >     colour = curve,
> >     linetype = curve
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::scale_colour_manual(values = curve_colours) +
> >   ggplot2::scale_linetype_manual(values = curve_types) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > x_grid = [step / 100 for step in range(-120, 81)]
> > curve_styles = {
> >     2: (":", "#E69F00"),
> >     4: ("--", "#0072B2"),
> >     8: ("-.", "#CC3377"),
> > }
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > for terms, (line_style, colour) in curve_styles.items():
> >     heights = [(1 - x**terms) / (1 - x) for x in x_grid]
> >     curve_label = f"{terms} terms"
> >     ax.plot(
> >         x_grid,
> >         heights,
> >         linestyle=line_style,
> >         color=colour,
> >         label=curve_label,
> >     )
> > inside = [x for x in x_grid if x > -1]
> > limits = [1 / (1 - x) for x in inside]
> > ax.plot(inside, limits, color="black", label="limit")
> > ax.set_xlabel("Value of x")
> > ax.set_ylabel("Sum")
> > fig.legend(loc="outside lower center", ncols=4)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Curves over x from -1.2 to 0.8. Sums of 2, 4 and 8 terms lie ever closer to a solid curve between -1 and 0.8. Near 0.8 the sum of 8 terms is still below it. Left of -1 the solid curve stops, and the sum of 8 terms falls away from the others.](algebra-power-series_files/figure-html/geometric-polynomials-r-1.png)](algebra-power-series_files/figure-html/geometric-polynomials-r-1.png "Figure 1: The sums of the first two, four, and eight terms of 1 + x + x^2 + \cdots, and their limit for x between -1 and 1.")
> >
> > ## Python
> >
> > [![Curves over x from -1.2 to 0.8. Sums of 2, 4 and 8 terms lie ever closer to a solid curve between -1 and 0.8. Near 0.8 the sum of 8 terms is still below it. Left of -1 the solid curve stops, and the sum of 8 terms falls away from the others.](algebra-power-series_files/figure-html/geometric-polynomials-python-1.png)](algebra-power-series_files/figure-html/geometric-polynomials-python-1.png "Figure 1: The sums of the first two, four, and eight terms of 1 + x + x^2 + \cdots, and their limit for x between -1 and 1.")
> >
> > Figure 1: The [sums](algebra-sums.llms.md#def-summation) of the first two, four, and eight terms of $1 + x + x^2 + \cdots$, and their [limit](algebra-polynomials.llms.md#def-sequence-limit) for $x$ between $-1$ and $1$.

> **NOTE:**
>
> **Definition 2 (Geometric series)**
>
> Let $a$ and $x$ be [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). The **geometric series** with first term $a$ and [ratio](algebra-sums.llms.md#def-ratio) $x$ is the [series](algebra-polynomials.llms.md#def-infinite-sum) that starts at $a$, with each later term $x$ times the one before it [\[3\]](#ref-wikipedia_geometric_series), [\[4\]](#ref-wiktionary_geometric_series):
>
> $$\sum_{k=0}^{\infty} a x^k \stackrel{\text{def}}{=}a + a x + a x^2 + \cdots
> \tag{3}$$

> **NOTE:**
>
> **Example 2 (A decimal that repeats)**
>
> In $0.121212\ldots$, two digits repeat. Each pair of digits is worth $\frac{1}{100}$ of the pair before it. So the number is a [geometric series](#def-geometric-series) with first term $\frac{12}{100}$ and [ratio](algebra-sums.llms.md#def-ratio) $\frac{1}{100}$:
>
> $$0.121212\ldots = \sum_{k=0}^{\infty} \frac{12}{100} \mathopen{}\left(\frac{1}{100}\right)\mathclose{}^k
> \tag{4}$$

> **NOTE:**
>
> **Theorem 1 (The powers of a number between** $-1$ and $1$ have a finite sum) Let $x$ be a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) whose [absolute value](algebra-basics.llms.md#def-absolute-value) is less than one, $\mathopen{}\left|x\right|\mathclose{} < 1$. Then the [geometric series](#def-geometric-series) of the [powers](algebra-basics.llms.md#def-power) of $x$ [converges](algebra-series.llms.md#def-convergent-series), and its [sum](algebra-polynomials.llms.md#def-infinite-sum) is the [reciprocal](https://morrison-lab.github.io/mcs/chapters/sets.html#def-reciprocal) of $1 - x$ [\[3\]](#ref-wikipedia_geometric_series):
>
> $$\sum_{k=0}^{\infty} x^k = \frac{1}{1 - x}
> \tag{5}$$
>
> If the absolute value of $x$ is one or more, the [series](algebra-polynomials.llms.md#def-infinite-sum) [diverges](algebra-polynomials.llms.md#def-divergent-sequence).

> **NOTE:**
>
> *Proof*. Let $s_n$ be the [sum](algebra-sums.llms.md#def-summation) of the first $n$ terms, $1 + x + \cdots + x^{n-1}$. The terms of $x s_n$ are the same ones, moved one place along. So $s_n - x s_n$ keeps only the first term of $s_n$ and the last term of the moved copy:
>
> $$(1 - x) s_n = 1 - x^n
> \tag{6}$$
>
> Suppose that $\mathopen{}\left|x\right|\mathclose{} < 1$. Then $x^n$ [converges](algebra-polynomials.llms.md#def-convergent-sequence) to zero, so $s_n$ converges to $\frac{1}{1 - x}$.
>
> Now suppose that $\mathopen{}\left|x\right|\mathclose{} \ge 1$. Then no term is closer to zero than $1$. So the terms do not go to zero, and [the series diverges](algebra-series.llms.md#lem-terms-vanish).

> **NOTE:**
>
> **Example 3 (A repeating decimal is a fraction)**
>
> The number $0.121212\ldots$ is [a geometric series](#exm-repeating-decimal). It is $\frac{12}{100}$ times the [series](algebra-polynomials.llms.md#def-infinite-sum) of the [powers](algebra-basics.llms.md#def-power) of $\frac{1}{100}$:
>
> $$\begin{aligned}
> 0.121212\ldots
> &= \frac{12}{100} \cdot\frac{1}{1 - \frac{1}{100}}
> \\
> &= \frac{4}{33}
> \end{aligned}
> \tag{7}$$
>
> Every decimal that repeats is a [fraction](algebra-sums.llms.md#def-quotient) of two [integers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-integers), by the same steps.

# 2 Radius of convergence of a power series

> **NOTE:**
>
> **Lemma 1 (A power series converges absolutely closer to zero than any number at which it converges)** Suppose that the [power series](#def-power-series) with [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) $c_0, c_1, \ldots$ [converges](algebra-series.llms.md#def-convergent-series) at a number $x_1$ other than zero. Let $x$ be closer to zero than $x_1$: $\mathopen{}\left|x\right|\mathclose{} < \mathopen{}\left|x_1\right|\mathclose{}$. Then the power series is [absolutely convergent](algebra-series.llms.md#def-absolutely-convergent) at $x$:
>
> $$\sum_{k=0}^{\infty} \mathopen{}\left|c_k x^k\right|\mathclose{} < \infty
> \tag{8}$$

> **NOTE:**
>
> *Proof*. The terms $c_k x_1^k$ [go to zero](algebra-series.llms.md#lem-terms-vanish). So from some [index](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set) on, their [absolute values](algebra-basics.llms.md#def-absolute-value) are at most $1$. Only [finitely many](https://morrison-lab.github.io/mcs/chapters/cardinality.html#def-finite-set) terms come before that index. So some number $M$ is at least $\mathopen{}\left|c_k x_1^k\right|\mathclose{}$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $k$.
>
> Let $q \stackrel{\text{def}}{=}\mathopen{}\left|x\right|\mathclose{} / \mathopen{}\left|x_1\right|\mathclose{}$, which is less than $1$. Then
>
> $$\begin{aligned}
> \mathopen{}\left|c_k x^k\right|\mathclose{}
> &= \mathopen{}\left|c_k x_1^k\right|\mathclose{} \, q^k
> \\
> &\le M q^k.
> \end{aligned}
> \tag{9}$$
>
> The [series](algebra-polynomials.llms.md#def-infinite-sum) of the terms $M q^k$ is $M$ times a [geometric series](#def-geometric-series), so it [converges](algebra-series.llms.md#def-convergent-series). So [the series of the smaller terms](algebra-series.llms.md#thm-comparison-test) $\mathopen{}\left|c_k x^k\right|\mathclose{}$ converges too.

> **NOTE:**
>
> **Example 4 (Convergence at** $-1$ settles every $x$ between $-1$ and $1$)
>
> Take the [power series](#def-power-series) with [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) $c_0 = 0$ and $c_k = \frac{1}{k}$ for $k \ge 1$:
>
> $$\sum_{k=1}^{\infty} \frac{x^k}{k} = x + \frac{x^2}{2} + \frac{x^3}{3} + \cdots
> \tag{10}$$
>
> At $x = -1$ its terms are those of the [harmonic series with alternating signs](algebra-series.llms.md#exm-conditionally-convergent), each times $-1$. So it [converges](algebra-series.llms.md#def-convergent-series) at $-1$. So [it is absolutely convergent](#lem-power-series-inside) at every $x$ between $-1$ and $1$. At $x = \frac{1}{2}$ it is [the series compared with powers of one half](algebra-series.llms.md#exm-comparison-test).

> **NOTE:**
>
> **Definition 3 (Radius of convergence)** The **radius of convergence** of a [power series](#def-power-series) with [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) $c_0, c_1, \ldots$ is the [supremum](algebra-convexity.llms.md#def-supremum) of the [absolute values](algebra-basics.llms.md#def-absolute-value) of the numbers $x$ at which it [converges](algebra-series.llms.md#def-convergent-series) [\[5\]](#ref-wikipedia_radius_of_convergence), [\[6\]](#ref-wiktionary_radius_of_convergence):
>
> $$R \stackrel{\text{def}}{=}\sup \mathopen{}\left\{\mathopen{}\left|x\right|\mathclose{} : \sum_{k=0}^{\infty} c_k x^k \text{ converges}\right\}\mathclose{}
> \tag{11}$$
>
> When these absolute values have no [upper bound](algebra-convexity.llms.md#def-upper-bound), $R$ is $\infty$.

> **NOTE:**
>
> **Example 5 (Three radii)** The [factorials](https://morrison-lab.github.io/mcs/chapters/growth-rates.html#def-factorial) $k!$ give [power series](#def-power-series) with the smallest and the largest [radius of convergence](#def-radius-of-convergence).
>
> - **Every [coefficient](algebra-polynomials.llms.md#def-polynomial-coefficient) is** $1$: [the series converges](#thm-geometric-series) when $\mathopen{}\left|x\right|\mathclose{} < 1$ and [diverges](algebra-polynomials.llms.md#def-divergent-sequence) otherwise. So $R = 1$.
> - **The coefficients are** $k!$: the term $k! \, x^k$ is $k x$ times the term before it. Unless $x$ is zero, $k \mathopen{}\left|x\right|\mathclose{}$ is more than $1$ from some $k$ on, and the terms then move away from zero. So [the series diverges](algebra-series.llms.md#lem-terms-vanish) at every $x$ other than zero. So $R = 0$.
> - **The coefficients are** $\frac{1}{k!}$: the term $\frac{x^k}{k!}$ is $\frac{x}{k}$ times the term before it. From some $k$ on, each term is at most half the size of the one before it. So [a comparison](algebra-series.llms.md#thm-comparison-test) with the [powers](algebra-basics.llms.md#def-power) of $\frac{1}{2}$ shows that the series [converges](algebra-series.llms.md#def-convergent-series) at every $x$. So $R = \infty$.
>
> [Figure 2](#fig-term-sizes) shows the terms of all three at $x = \frac{1}{2}$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > power_column <- rep(
> >   0:12,
> >   times = 3
> > )
> > coefficient_names <- c("1", "k!", "1/k!")
> > name_column <- rep(
> >   coefficient_names,
> >   each = 13
> > )
> > term_sizes <- tibble::tibble(
> >   k = power_column,
> >   coefficient = name_column
> > ) |>
> >   dplyr::mutate(
> >     size = dplyr::case_match(
> >       coefficient,
> >       "1" ~ 0.5^k,
> >       "k!" ~ factorial(k) * 0.5^k,
> >       "1/k!" ~ 0.5^k / factorial(k)
> >     )
> >   ) |>
> >   labelled::set_variable_labels(
> >     k = "Power, k",
> >     size = "Size of the term",
> >     coefficient = "Coefficient"
> >   )
> > term_sizes |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = k,
> >     y = size,
> >     colour = coefficient,
> >     shape = coefficient
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::geom_point(size = 2) +
> >   ggplot2::scale_y_log10() +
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
> > powers = range(13)
> > factorials = [math.factorial(k) for k in powers]
> > halves = [0.5**k for k in powers]
> > term_sizes = {
> >     "1": halves,
> >     "k!": [halves[k] * factorials[k] for k in powers],
> >     "1/k!": [halves[k] / factorials[k] for k in powers],
> > }
> > markers = ["o", "^", "s"]
> > named_sizes = term_sizes.items()
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > for (name, sizes), marker in zip(named_sizes, markers, strict=True):
> >     ax.plot(powers, sizes, marker=marker, label=name)
> > ax.set_yscale("log")
> > ax.set_xlabel("Power, k")
> > ax.set_ylabel("Size of the term")
> > fig.legend(loc="outside lower center", ncols=3, title="Coefficient")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Three lines of term sizes on a log axis, for k from 0 to 12. With coefficients 1 the line falls steadily. With 1 over k factorial it falls ever faster. With k factorial it dips to 0.5, then rises past 100000.](algebra-power-series_files/figure-html/term-sizes-r-3.png)](algebra-power-series_files/figure-html/term-sizes-r-3.png "Figure 2: The terms of three power series at x = \frac{1}{2}, on a log axis.  With the coefficients k!, the terms stop falling and grow.")
> >
> > ## Python
> >
> > [![Three lines of term sizes on a log axis, for k from 0 to 12. With coefficients 1 the line falls steadily. With 1 over k factorial it falls ever faster. With k factorial it dips to 0.5, then rises past 100000.](algebra-power-series_files/figure-html/term-sizes-python-1.png)](algebra-power-series_files/figure-html/term-sizes-python-1.png "Figure 2: The terms of three power series at x = \frac{1}{2}, on a log axis.  With the coefficients k!, the terms stop falling and grow.")
> >
> > Figure 2: The terms of three [power series](#def-power-series) at $x = \frac{1}{2}$, on a [log](algebra-exponentials.llms.md#def-logarithm) axis. With the [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) $k!$, the terms stop falling and grow.

> **NOTE:**
>
> **Theorem 2 (A power series converges inside its radius of convergence and diverges outside it)** Let $R$ be the [radius of convergence](#def-radius-of-convergence) of a [power series](#def-power-series) with [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) $c_0, c_1, \ldots$. If $x$ is closer to zero than $R$, $\mathopen{}\left|x\right|\mathclose{} < R$, then the [series](algebra-polynomials.llms.md#def-infinite-sum) is [absolutely convergent](algebra-series.llms.md#def-absolutely-convergent) [\[5\]](#ref-wikipedia_radius_of_convergence):
>
> $$\sum_{k=0}^{\infty} \mathopen{}\left|c_k x^k\right|\mathclose{} < \infty
> \tag{12}$$
>
> If $x$ is farther from zero than $R$, $\mathopen{}\left|x\right|\mathclose{} > R$, then the series [diverges](algebra-polynomials.llms.md#def-divergent-sequence).

> **NOTE:**
>
> *Proof*. Suppose that $\mathopen{}\left|x\right|\mathclose{} < R$. The [supremum](algebra-convexity.llms.md#def-supremum) $R$ is the smallest [upper bound](algebra-convexity.llms.md#def-upper-bound) of the [absolute values](algebra-basics.llms.md#def-absolute-value) at which the [series](algebra-polynomials.llms.md#def-infinite-sum) [converges](algebra-series.llms.md#def-convergent-series). So $\mathopen{}\left|x\right|\mathclose{}$ is not an upper bound of them. So the series converges at some number $x_1$ that is farther from zero than $x$. So [it is absolutely convergent at](#lem-power-series-inside) $x$.
>
> Now suppose that $\mathopen{}\left|x\right|\mathclose{} > R$. If the series converged at $x$, then $\mathopen{}\left|x\right|\mathclose{}$ would be one of those absolute values, and $R$ would not be an upper bound of them. So the series [diverges](algebra-polynomials.llms.md#def-divergent-sequence) at $x$.

> **NOTE:**
>
> **Example 6 (The theorem leaves out the two ends)** The [power series](#def-power-series) in [Equation 10](#eq-log-series) [converges](algebra-series.llms.md#def-convergent-series) at $x = -1$. At $x = 1$ it is the [harmonic series](algebra-series.llms.md#exm-harmonic-series), which [diverges](algebra-polynomials.llms.md#def-divergent-sequence). [A series diverges outside its radius and converges inside it](#thm-radius-of-convergence). So the [radius of convergence](#def-radius-of-convergence) is exactly $1$. Both ends of the [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) are at distance $1$ from zero, and the series converges at only one of them. [Figure 3](#fig-radius-endpoints) shows the [partial sums](algebra-polynomials.llms.md#def-partial-sum) at both ends, at one [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) inside, and at one outside.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > term_numbers <- 1:30
> > point_values <- c(-1, 0.9, 1, 1.1)
> > point_rows <- tibble::tibble(point = point_values)
> > endpoint_sums <- tibble::tibble(index = term_numbers) |>
> >   dplyr::cross_join(point_rows) |>
> >   dplyr::mutate(
> >     partial_sum = cumsum(point^index / index),
> >     .by = point
> >   ) |>
> >   dplyr::mutate(point = factor(point)) |>
> >   labelled::set_variable_labels(
> >     index = "Number of terms, n",
> >     partial_sum = "Partial sum",
> >     point = "Value of x"
> >   )
> > line_colours <- c("#0072B2", "#E69F00", "black", "#CC3377")
> > endpoint_sums |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = partial_sum,
> >     colour = point,
> >     linetype = point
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
> > term_numbers = range(1, 31)
> > point_styles = {
> >     -1: ("-", "#0072B2"),
> >     0.9: ("--", "#E69F00"),
> >     1: (":", "black"),
> >     1.1: ("-.", "#CC3377"),
> > }
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > for point, (line_style, colour) in point_styles.items():
> >     terms = [point**k / k for k in term_numbers]
> >     running_sums = itertools.accumulate(terms)
> >     partial_sums = list(running_sums)
> >     ax.plot(
> >         term_numbers,
> >         partial_sums,
> >         linestyle=line_style,
> >         color=colour,
> >         label=point,
> >     )
> > ax.set_xlabel("Number of terms, n")
> > ax.set_ylabel("Partial sum")
> > fig.legend(loc="outside lower center", ncols=4, title="Value of x")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Four lines over 1 to 30 terms. At x = -1 the sums settle near -0.7, and at x = 0.9 near 2.3. At x = 1 they rise slowly to 4. At x = 1.1 they rise ever faster, past 8.](algebra-power-series_files/figure-html/radius-endpoints-r-3.png)](algebra-power-series_files/figure-html/radius-endpoints-r-3.png "Figure 3: The first thirty partial sums of x + \frac{x^2}{2} + \frac{x^3}{3} + \cdots at four values of x. At -1 and 0.9 they settle. At 1 and 1.1 they grow without bound.")
> >
> > ## Python
> >
> > [![Four lines over 1 to 30 terms. At x = -1 the sums settle near -0.7, and at x = 0.9 near 2.3. At x = 1 they rise slowly to 4. At x = 1.1 they rise ever faster, past 8.](algebra-power-series_files/figure-html/radius-endpoints-python-1.png)](algebra-power-series_files/figure-html/radius-endpoints-python-1.png "Figure 3: The first thirty partial sums of x + \frac{x^2}{2} + \frac{x^3}{3} + \cdots at four values of x. At -1 and 0.9 they settle. At 1 and 1.1 they grow without bound.")
> >
> > Figure 3: The first thirty [partial sums](algebra-polynomials.llms.md#def-partial-sum) of $x + \frac{x^2}{2} + \frac{x^3}{3} + \cdots$ at four values of $x$. At $-1$ and $0.9$ they settle. At $1$ and $1.1$ they grow [without bound](algebra-polynomials.llms.md#def-diverges-to-infinity).

# Definitions on this page

- [Definition 1 (Power series)](#def-power-series)
- [Definition 2 (Geometric series)](#def-geometric-series)
- [Definition 3 (Radius of convergence)](#def-radius-of-convergence)

Back to top

## References

\[1\]

Wikipedia contributors, “Power series — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Power_series>

\[2\]

Wiktionary contributors, “Power series — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/power_series>

\[3\]

Wikipedia contributors, “Geometric series — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Geometric_series>

\[4\]

Wiktionary contributors, “Geometric series — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/geometric_series>

\[5\]

Wikipedia contributors, “Radius of convergence — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Radius_of_convergence>

\[6\]

Wiktionary contributors, “Radius of convergence — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/radius_of_convergence>
