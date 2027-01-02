# Convergence of Series

Code

Published

Last modified: 2027-01-02 02:34:50 (PST)

# 1 Series of real numbers

> **NOTE:**
>
> **Definition 1 (Convergent series)** Let $a_1, a_2, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers), with [partial sums](algebra-polynomials.llms.md#def-partial-sum) $s_n$. If the partial sums [converge](algebra-polynomials.llms.md#def-convergent-sequence), then the [series](algebra-polynomials.llms.md#def-infinite-sum) of the terms is a **convergent series**, and its [sum](algebra-polynomials.llms.md#def-infinite-sum) is the [limit](algebra-polynomials.llms.md#def-sequence-limit) of the partial sums [\[1\]](#ref-wikipedia_convergent_series), [\[2\]](#ref-wiktionary_convergent_series):
>
> $$\sum_{i=1}^{\infty} a_i \stackrel{\text{def}}{=}\lim_{n \to \infty} s_n
> \tag{1}$$
>
> Otherwise, the series [diverges](algebra-polynomials.llms.md#def-divergent-sequence). A convergent series with no negative term has the same sum under the [definition for non-negative terms](algebra-polynomials.llms.md#def-infinite-sum). That definition also gives a sum to a divergent series with no negative term. Its sum is $\infty$.

> **NOTE:**
>
> **Example 1 (A series whose terms change sign)** Each term of the [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) $1, -\frac{1}{2}, \frac{1}{4}, -\frac{1}{8}, \ldots$ is $-\frac{1}{2}$ times the term before it:
>
> $$a_i \stackrel{\text{def}}{=}\mathopen{}\left(-\frac{1}{2}\right)\mathclose{}^{i-1}
> \tag{2}$$
>
> The terms of $-\frac{1}{2} s_n$ are those of the [partial sum](algebra-polynomials.llms.md#def-partial-sum) $s_n$, moved one place along. So $s_n + \frac{1}{2} s_n$ keeps only the first term of $s_n$ and the last term of the moved copy:
>
> $$\frac{3}{2} s_n = 1 - \mathopen{}\left(-\frac{1}{2}\right)\mathclose{}^{n}
> \tag{3}$$
>
> The [power](algebra-basics.llms.md#def-power) goes to zero. So the [series](algebra-polynomials.llms.md#def-infinite-sum) [converges](#def-convergent-series):
>
> $$\sum_{i=1}^{\infty} \mathopen{}\left(-\frac{1}{2}\right)\mathclose{}^{i-1} = \frac{2}{3}
> \tag{4}$$
>
> [Figure 1](#fig-halving-sums) shows the [partial sums](algebra-polynomials.llms.md#def-partial-sum) on alternate sides of $\frac{2}{3}$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > number_ticks <- c(2, 4, 6, 8, 10)
> > halving_sums <- tibble::tibble(index = 1:10) |>
> >   dplyr::mutate(
> >     term = (-1 / 2)^(index - 1),
> >     partial_sum = cumsum(term)
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Number of terms, n",
> >     partial_sum = "Partial sum"
> >   )
> >
> > halving_sums |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = partial_sum
> >   ) +
> >   ggplot2::geom_hline(
> >     yintercept = 2 / 3,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_line(colour = "grey50") +
> >   ggplot2::scale_x_continuous(breaks = number_ticks) +
> >   ggplot2::geom_point(
> >     colour = "#0072B2",
> >     size = 2
> >   )
> > ```
> >
> > Show code
> >
> > ``` python
> > import itertools
> >
> > import matplotlib.pyplot as plt
> >
> > indices = range(1, 11)
> > terms = [(-1 / 2) ** (i - 1) for i in indices]
> > running_sums = itertools.accumulate(terms)
> > partial_sums = list(running_sums)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.axhline(2 / 3, linestyle="--", color="black")
> > ax.plot(indices, partial_sums, "-", color="gray")
> > ax.plot(indices, partial_sums, "o", color="#0072B2")
> > ax.set_xlabel("Number of terms, n")
> > ax.set_ylabel("Partial sum")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Joined dots for n from 1 to 10. They start at 1, fall to 0.5, rise to 0.75, and keep crossing a dashed line at two thirds, each time by half as much.](algebra-series_files/figure-html/halving-sums-r-1.png)](algebra-series_files/figure-html/halving-sums-r-1.png "Figure 1: The first ten partial sums of the series 1 - \frac{1}{2} + \frac{1}{4} - \frac{1}{8} + \cdots. They converge to \frac{2}{3} (dashed line).  The horizontal axis is labeled at every second number, because more labels would crowd it.")
> >
> > ## Python
> >
> > [![Joined dots for n from 1 to 10. They start at 1, fall to 0.5, rise to 0.75, and keep crossing a dashed line at two thirds, each time by half as much.](algebra-series_files/figure-html/halving-sums-python-1.png)](algebra-series_files/figure-html/halving-sums-python-1.png "Figure 1: The first ten partial sums of the series 1 - \frac{1}{2} + \frac{1}{4} - \frac{1}{8} + \cdots. They converge to \frac{2}{3} (dashed line).  The horizontal axis is labeled at every second number, because more labels would crowd it.")
> >
> > Figure 1: The first ten [partial sums](algebra-polynomials.llms.md#def-partial-sum) of the [series](algebra-polynomials.llms.md#def-infinite-sum) $1 - \frac{1}{2} + \frac{1}{4} - \frac{1}{8} + \cdots$. They [converge](algebra-polynomials.llms.md#def-convergent-sequence) to $\frac{2}{3}$ (dashed [line](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane)). The horizontal axis is labeled at every second number, because more labels would crowd it.

> **NOTE:**
>
> **Lemma 1 (The terms of a convergent series converge to zero)** Let $a_1, a_2, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) whose [series](algebra-polynomials.llms.md#def-infinite-sum) [converges](#def-convergent-series). Then the terms [converge](algebra-polynomials.llms.md#def-convergent-sequence) to zero [\[1\]](#ref-wikipedia_convergent_series):
>
> $$\lim_{n \to \infty} a_n = 0
> \tag{5}$$

> **NOTE:**
>
> *Proof*. Let $L$ be the [sum](algebra-polynomials.llms.md#def-infinite-sum) of the [series](algebra-polynomials.llms.md#def-infinite-sum), and let $\varepsilon> 0$. The [partial sums](algebra-polynomials.llms.md#def-partial-sum) $s_n$ [converge](algebra-polynomials.llms.md#def-convergent-sequence) to $L$. So from some [index](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set) on, $s_n$ and $s_{n-1}$ are both within $\frac{\varepsilon}{2}$ of $L$. Each term $a_n$ is the [difference](algebra-basics.llms.md#def-signed-difference) $s_n - s_{n-1}$, which is $(s_n - L) - (s_{n-1} - L)$. So
>
> $$\begin{aligned}
> \mathopen{}\left|a_n\right|\mathclose{}
> &\le \mathopen{}\left|s_n - L\right|\mathclose{} + \mathopen{}\left|s_{n-1} - L\right|\mathclose{}
> \\
> &< \varepsilon.
> \end{aligned}
> \tag{6}$$

> **NOTE:**
>
> **Example 2 (Terms that go to zero too slowly)** The terms $\frac{1}{i}$ [converge](algebra-polynomials.llms.md#def-convergent-sequence) to zero. Their [series](algebra-polynomials.llms.md#def-infinite-sum), the *harmonic series*, still [diverges](algebra-polynomials.llms.md#def-divergent-sequence) [\[3\]](#ref-wikipedia_harmonic_series). Put the terms after the first into groups that end at $\frac{1}{2}, \frac{1}{4}, \frac{1}{8}$, and so on:
>
> $$1 + \frac{1}{2} + \mathopen{}\left(\frac{1}{3} + \frac{1}{4}\right)\mathclose{} + \mathopen{}\left(\frac{1}{5} + \cdots + \frac{1}{8}\right)\mathclose{} + \cdots
> \tag{7}$$
>
> The group that ends at $\frac{1}{2^k}$ has $2^{k-1}$ terms. Each of them is at least $\frac{1}{2^k}$. So the group adds at least $\frac{1}{2}$. After $k$ groups, the [partial sum](algebra-polynomials.llms.md#def-partial-sum) is at least $1 + \frac{k}{2}$. So the partial sums have no [upper bound](algebra-convexity.llms.md#def-upper-bound), and they [diverge to infinity](algebra-polynomials.llms.md#def-diverges-to-infinity). [Figure 2](#fig-harmonic-sums) shows how slowly they grow.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > group_ticks <- c(0, 2, 4, 6, 8, 10)
> > harmonic_sums <- tibble::tibble(index = 1:1024) |>
> >   dplyr::mutate(
> >     term = 1 / index,
> >     partial_sum = cumsum(term),
> >     groups = log2(index)
> >   ) |>
> >   dplyr::filter(groups %% 1 == 0)
> > sum_rows <- harmonic_sums |>
> >   dplyr::transmute(
> >     groups,
> >     height = partial_sum,
> >     quantity = "partial sum"
> >   )
> > bound_rows <- harmonic_sums |>
> >   dplyr::transmute(
> >     groups,
> >     height = 1 + groups / 2,
> >     quantity = "lower bound"
> >   )
> > dot_colours <- c("#D55E00", "#0072B2")
> > dot_shapes <- c(17, 16)
> > sum_rows |>
> >   dplyr::bind_rows(bound_rows) |>
> >   labelled::set_variable_labels(
> >     groups = "Number of groups, k",
> >     height = "Sum",
> >     quantity = "Dots"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = groups,
> >     y = height,
> >     colour = quantity,
> >     shape = quantity
> >   ) +
> >   ggplot2::geom_point(size = 2) +
> >   ggplot2::scale_x_continuous(breaks = group_ticks) +
> >   ggplot2::scale_colour_manual(values = dot_colours) +
> >   ggplot2::scale_shape_manual(values = dot_shapes) +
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
> > terms = [1 / i for i in range(1, 1025)]
> > running_sums = itertools.accumulate(terms)
> > partial_sums = list(running_sums)
> > groups = range(11)
> > grouped_sums = [partial_sums[2**k - 1] for k in groups]
> > lower_bounds = [1 + k / 2 for k in groups]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.plot(groups, lower_bounds, "^", color="#D55E00", label="lower bound")
> > ax.plot(groups, grouped_sums, "o", color="#0072B2", label="partial sum")
> > ax.set_xlabel("Number of groups, k")
> > ax.set_ylabel("Sum")
> > fig.legend(loc="outside lower center", ncols=2, title="Dots")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Round dots for the partial sums and triangles for the lower bound, for 0 to 10 groups. Both rise in nearly straight lines. The partial sums reach 7.5 after 1024 terms, and the lower bound reaches 6.](algebra-series_files/figure-html/harmonic-sums-r-3.png)](algebra-series_files/figure-html/harmonic-sums-r-3.png "Figure 2: The partial sums of \frac{1}{i} after 2^k terms (round dots) and their lower bounds 1 + \frac{k}{2} (triangles). Each group has twice as many terms as the one before it, and the partial sum goes up by at least \frac{1}{2} each time. The horizontal axis is labeled at every second number, because more labels would crowd it.")
> >
> > ## Python
> >
> > [![Round dots for the partial sums and triangles for the lower bound, for 0 to 10 groups. Both rise in nearly straight lines. The partial sums reach 7.5 after 1024 terms, and the lower bound reaches 6.](algebra-series_files/figure-html/harmonic-sums-python-1.png)](algebra-series_files/figure-html/harmonic-sums-python-1.png "Figure 2: The partial sums of \frac{1}{i} after 2^k terms (round dots) and their lower bounds 1 + \frac{k}{2} (triangles). Each group has twice as many terms as the one before it, and the partial sum goes up by at least \frac{1}{2} each time. The horizontal axis is labeled at every second number, because more labels would crowd it.")
> >
> > Figure 2: The [partial sums](algebra-polynomials.llms.md#def-partial-sum) of $\frac{1}{i}$ after $2^k$ terms (round dots) and their [lower bounds](algebra-convexity.llms.md#def-lower-bound) $1 + \frac{k}{2}$ (triangles). Each group has twice as many terms as the one before it, and the partial sum goes up by at least $\frac{1}{2}$ each time. The horizontal axis is labeled at every second number, because more labels would crowd it.

# 2 Comparison

> **NOTE:**
>
> **Theorem 1 (Comparison test: a series with smaller non-negative terms also converges)** Let $a_1, a_2, \ldots$ and $b_1, b_2, \ldots$ be [sequences](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of non-negative [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). Suppose that no $a_i$ is larger than $b_i$: $a_i \le b_i$ [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $i$. If the [series](algebra-polynomials.llms.md#def-infinite-sum) of the larger terms [converges](#def-convergent-series), then the series of the smaller terms converges to a [sum](algebra-polynomials.llms.md#def-infinite-sum) that is no larger [\[4\]](#ref-wikipedia_direct_comparison_test):
>
> $$\sum_{i=1}^{\infty} a_i \le \sum_{i=1}^{\infty} b_i
> \tag{8}$$

> **NOTE:**
>
> *Proof*. Let $s_n$ be the [partial sums](algebra-polynomials.llms.md#def-partial-sum) of the smaller terms, and let $t_n$ be those of the larger terms. Let $T$ be the [sum](algebra-polynomials.llms.md#def-infinite-sum) of the larger terms. No term is negative, so [the partial sums never go down](algebra-polynomials.llms.md#lem-nonneg-series). A [non-decreasing sequence](algebra-polynomials.llms.md#def-non-decreasing) never goes above its [limit](algebra-polynomials.llms.md#def-sequence-limit). So
>
> $$\begin{aligned}
> s_n
> &\le t_n
> \\
> &\le T.
> \end{aligned}
> \tag{9}$$
>
> The [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) $(s_n)$ is [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing) and [bounded](algebra-convexity.llms.md#def-bounded). So [it converges](algebra-sequences.llms.md#thm-monotone-convergence) to the [supremum](algebra-convexity.llms.md#def-supremum) of its terms. $T$ is an [upper bound](algebra-convexity.llms.md#def-upper-bound) of those terms, and the supremum is the smallest upper bound, so the supremum is at most $T$.

> **NOTE:**
>
> **Example 3 (Comparing with powers of one half)**
>
> The terms $\frac{1}{2^i}$ have the [partial sums](algebra-polynomials.llms.md#def-partial-sum)
>
> $$\sum_{i=1}^n\frac{1}{2^i} = 1 - \frac{1}{2^n},
> \tag{10}$$
>
> which [converge](algebra-polynomials.llms.md#def-convergent-sequence) to $1$. Dividing each term by its [index](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set) makes it no larger:
>
> $$\frac{1}{i \, 2^i} \le \frac{1}{2^i}
> \tag{11}$$
>
> So [the series of the smaller terms converges](#thm-comparison-test), and its [sum](algebra-polynomials.llms.md#def-infinite-sum) is at most $1$. The comparison does not give the sum itself. The first thirty terms add up to about $0.693$:
>
> $$\sum_{i=1}^{30} \frac{1}{i \, 2^i} \approx 0.693
> \tag{12}$$

# 3 Absolute convergence

> **NOTE:**
>
> **Definition 2 (Absolutely convergent series)** Let $a_1, a_2, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). Its [series](algebra-polynomials.llms.md#def-infinite-sum) is **absolutely convergent** if the series of the [absolute values](algebra-basics.llms.md#def-absolute-value) of the terms [converges](#def-convergent-series) [\[5\]](#ref-wikipedia_absolute_convergence), [\[6\]](#ref-wiktionary_absolutely_convergent):
>
> $$\sum_{i=1}^{\infty} \mathopen{}\left|a_i\right|\mathclose{} < \infty
> \tag{13}$$

> **NOTE:**
>
> **Example 4 (Signs chosen by a coin)** Toss a coin once for each [positive integer](https://morrison-lab.github.io/mcs/chapters/sets.html#def-positive-integer) $i$. Let $a_i$ be $\frac{1}{2^i}$ after a head and $-\frac{1}{2^i}$ after a tail. The [absolute values](algebra-basics.llms.md#def-absolute-value) do not depend on the coin:
>
> $$\sum_{i=1}^{\infty} \mathopen{}\left|a_i\right|\mathclose{} = \sum_{i=1}^{\infty} \frac{1}{2^i}
> \tag{14}$$
>
> [The sum on the right is](#exm-comparison-test) $1$. So the [series](algebra-polynomials.llms.md#def-infinite-sum) of the terms $a_i$ is [absolutely convergent](#def-absolutely-convergent), whatever the coin shows. [Figure 3](#fig-coin-sums) shows the [partial sums](algebra-polynomials.llms.md#def-partial-sum) for five [sequences](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of tosses.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > number_ticks <- c(2, 4, 6, 8, 10)
> > set.seed(2027)
> > coin_signs <- c(-1, 1)
> > run_names <- as.character(1:5)
> > run_column <- rep(
> >   run_names,
> >   each = 10
> > )
> > index_column <- rep(
> >   1:10,
> >   times = 5
> > )
> > coin_sums <- tibble::tibble(
> >   run = run_column,
> >   index = index_column
> > ) |>
> >   dplyr::mutate(
> >     toss = sample(
> >       coin_signs,
> >       size = dplyr::n(),
> >       replace = TRUE
> >     ),
> >     term = toss / 2^index
> >   ) |>
> >   dplyr::mutate(
> >     partial_sum = cumsum(term),
> >     .by = run
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Number of terms, n",
> >     partial_sum = "Partial sum",
> >     run = "Sequence of tosses"
> >   )
> > coin_sums |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = partial_sum,
> >     colour = run,
> >     linetype = run
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::scale_x_continuous(breaks = number_ticks) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import itertools
> > import random
> >
> > import matplotlib.pyplot as plt
> >
> > random.seed(2027)
> > indices = range(1, 11)
> > line_styles = ["-", "--", "-.", ":", (0, (5, 1))]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > for run, line_style in enumerate(line_styles, start=1):
> >     terms = [random.choice((-1, 1)) / 2**i for i in indices]
> >     running_sums = itertools.accumulate(terms)
> >     partial_sums = list(running_sums)
> >     ax.plot(indices, partial_sums, linestyle=line_style, label=run)
> > ax.set_xlabel("Number of terms, n")
> > ax.set_ylabel("Partial sum")
> > fig.legend(loc="outside lower center", ncols=5, title="Sequence of tosses")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Five broken lines for n from 1 to 10. Each starts at one half or minus one half and jumps up or down by half as much at each step. After about seven steps every line is almost flat, at a height between minus 1 and 1.](algebra-series_files/figure-html/coin-sums-r-3.png)](algebra-series_files/figure-html/coin-sums-r-3.png "Figure 3: Five sequences of simulated coin tosses. Each line joins the partial sums of \pm\frac{1}{2^i}, with the signs from one sequence.  Every line settles at its own limit. The horizontal axis is labeled at every second number, because more labels would crowd it.")
> >
> > ## Python
> >
> > [![Five broken lines for n from 1 to 10. Each starts at one half or minus one half and jumps up or down by half as much at each step. After about seven steps every line is almost flat, at a height between minus 1 and 1.](algebra-series_files/figure-html/coin-sums-python-1.png)](algebra-series_files/figure-html/coin-sums-python-1.png "Figure 3: Five sequences of simulated coin tosses. Each line joins the partial sums of \pm\frac{1}{2^i}, with the signs from one sequence.  Every line settles at its own limit. The horizontal axis is labeled at every second number, because more labels would crowd it.")
> >
> > Figure 3: Five [sequences](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of simulated coin tosses. Each [line](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane) joins the [partial sums](algebra-polynomials.llms.md#def-partial-sum) of $\pm\frac{1}{2^i}$, with the signs from one sequence. Every line settles at its own [limit](algebra-polynomials.llms.md#def-sequence-limit). The horizontal axis is labeled at every second number, because more labels would crowd it.

> **NOTE:**
>
> **Theorem 2 (An absolutely convergent series converges)** Let $a_1, a_2, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) whose [series](algebra-polynomials.llms.md#def-infinite-sum) is [absolutely convergent](#def-absolutely-convergent). Then the series itself [converges](#def-convergent-series) [\[5\]](#ref-wikipedia_absolute_convergence): there is a real number $L$ with
>
> $$\sum_{i=1}^{\infty} a_i = L.
> \tag{15}$$

> **NOTE:**
>
> *Proof*. Let $b_i \stackrel{\text{def}}{=}a_i + \mathopen{}\left|a_i\right|\mathclose{}$. It is $0$ for a negative $a_i$. Otherwise it is $2 \mathopen{}\left|a_i\right|\mathclose{}$. So $b_i$ lies between $0$ and $2 \mathopen{}\left|a_i\right|\mathclose{}$:
>
> $$b_i \in [0, 2 \mathopen{}\left|a_i\right|\mathclose{}]
> \tag{16}$$
>
> The [series](algebra-polynomials.llms.md#def-infinite-sum) of the terms $2 \mathopen{}\left|a_i\right|\mathclose{}$ [converges](#def-convergent-series), since each of its [partial sums](algebra-polynomials.llms.md#def-partial-sum) is twice a partial sum of the series of [absolute values](algebra-basics.llms.md#def-absolute-value). So [the series of the terms](#thm-comparison-test) $b_i$ converges.
>
> Let $s_n$, $u_n$, and $v_n$ be the partial sums for the terms $a_i$, $b_i$, and $\mathopen{}\left|a_i\right|\mathclose{}$. Each $a_i$ is $b_i - \mathopen{}\left|a_i\right|\mathclose{}$. So each $s_n$ is $u_n - v_n$. Let $U$ and $V$ be the [limits](algebra-polynomials.llms.md#def-sequence-limit) of $(u_n)$ and $(v_n)$, and let $\varepsilon> 0$. From some [index](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set) on, $u_n$ is within $\frac{\varepsilon}{2}$ of $U$, and $v_n$ is within $\frac{\varepsilon}{2}$ of $V$:
>
> $$\begin{aligned}
> \mathopen{}\left|s_n - (U - V)\right|\mathclose{}
> &\le \mathopen{}\left|u_n - U\right|\mathclose{} + \mathopen{}\left|v_n - V\right|\mathclose{}
> \\
> &< \varepsilon
> \end{aligned}
> \tag{17}$$
>
> So $(s_n)$ [converges](algebra-polynomials.llms.md#def-convergent-sequence) to $U - V$.

> **NOTE:**
>
> **Example 5 (Every sequence of tosses gives a sum)**
>
> The [series](algebra-polynomials.llms.md#def-infinite-sum) whose [signs come from a coin](#exm-absolutely-convergent) is [absolutely convergent](#def-absolutely-convergent). So [it converges](#thm-absolute-convergence) [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of tosses. No [formula](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-closed-form-expression) for the [partial sums](algebra-polynomials.llms.md#def-partial-sum) is needed. The largest [sum](algebra-polynomials.llms.md#def-infinite-sum) is $1$, for a sequence with only heads. The smallest is $-1$, for a sequence with only tails.

> **NOTE:**
>
> **Definition 3 (Conditionally convergent series)** A [series](algebra-polynomials.llms.md#def-infinite-sum) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) is **conditionally convergent** if it [converges](#def-convergent-series) but is not [absolutely convergent](#def-absolutely-convergent) [\[7\]](#ref-wikipedia_conditional_convergence), [\[8\]](#ref-wiktionary_conditionally_convergent).

> **NOTE:**
>
> **Example 6 (The harmonic series with alternating signs)** Give the terms of the [harmonic series](#exm-harmonic-series) alternating signs:
>
> $$\sum_{i=1}^{\infty} \frac{(-1)^{i+1}}{i} = 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots
> \tag{18}$$
>
> The [absolute values](algebra-basics.llms.md#def-absolute-value) are the terms of the harmonic series, whose [series](algebra-polynomials.llms.md#def-infinite-sum) [diverges](algebra-polynomials.llms.md#def-divergent-sequence). So this series is not [absolutely convergent](#def-absolutely-convergent). [Figure 4](#fig-alternating-sums) shows that it still [converges](#def-convergent-series):
>
> - After an even number of terms, the [partial sum](algebra-polynomials.llms.md#def-partial-sum) is a [sum](algebra-sums.llms.md#def-summation) of pairs, $\mathopen{}\left(1 - \frac{1}{2}\right)\mathclose{} + \mathopen{}\left(\frac{1}{3} - \frac{1}{4}\right)\mathclose{} + \cdots$. Each pair is positive. So these partial sums go up.
> - The same partial sums are $1 - \mathopen{}\left(\frac{1}{2} - \frac{1}{3}\right)\mathclose{} - \mathopen{}\left(\frac{1}{4} - \frac{1}{5}\right)\mathclose{} - \cdots$. Every number subtracted from $1$ is positive. So these partial sums stay below $1$. So [they converge](algebra-sequences.llms.md#thm-monotone-convergence).
> - After an odd number $n$ of terms, the partial sum is the one before it plus $\frac{1}{n}$. The added term goes to zero. So these partial sums have the same [limit](algebra-polynomials.llms.md#def-sequence-limit).
>
> The limit is ${\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}} \approx 0.693$ [\[7\]](#ref-wikipedia_conditional_convergence). So the series is [conditionally convergent](#def-conditionally-convergent).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > alternating_sums <- tibble::tibble(index = 1:30) |>
> >   dplyr::mutate(
> >     term = (-1)^(index + 1) / index,
> >     partial_sum = cumsum(term),
> >     parity = dplyr::if_else(
> >       index %% 2 == 0,
> >       "even",
> >       "odd"
> >     )
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Number of terms, n",
> >     partial_sum = "Partial sum",
> >     parity = "Number of terms"
> >   )
> > parity_colours <- c("#0072B2", "#D55E00")
> > limit_value <- log(2)
> > alternating_sums |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = partial_sum,
> >     colour = parity,
> >     shape = parity
> >   ) +
> >   ggplot2::geom_hline(
> >     yintercept = limit_value,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_point(size = 2) +
> >   ggplot2::scale_colour_manual(values = parity_colours) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import itertools
> > import math
> >
> > import matplotlib.pyplot as plt
> >
> > terms = [(-1) ** (i + 1) / i for i in range(1, 31)]
> > running_sums = itertools.accumulate(terms)
> > partial_sums = list(running_sums)
> > odd_counts = range(1, 31, 2)
> > even_counts = range(2, 31, 2)
> > odd_sums = partial_sums[0::2]
> > even_sums = partial_sums[1::2]
> > limit_value = math.log(2)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.axhline(limit_value, linestyle="--", color="black")
> > ax.plot(even_counts, even_sums, "o", color="#0072B2", label="even")
> > ax.plot(odd_counts, odd_sums, "^", color="#D55E00", label="odd")
> > ax.set_xlabel("Number of terms, n")
> > ax.set_ylabel("Partial sum")
> > fig.legend(loc="outside lower center", ncols=2, title="Number of terms")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Dots for n from 1 to 30. After an odd number of terms the sums are triangles that fall from 1. After an even number they are round dots that rise from 0.5. Both close in on a dashed line at 0.693.](algebra-series_files/figure-html/alternating-sums-r-3.png)](algebra-series_files/figure-html/alternating-sums-r-3.png "Figure 4: The first thirty partial sums of 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots. The sums of an even number of terms (round dots) go up. The sums of an odd number (triangles) go down. Both converge to {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}} (dashed line). ")
> >
> > ## Python
> >
> > [![Dots for n from 1 to 30. After an odd number of terms the sums are triangles that fall from 1. After an even number they are round dots that rise from 0.5. Both close in on a dashed line at 0.693.](algebra-series_files/figure-html/alternating-sums-python-1.png)](algebra-series_files/figure-html/alternating-sums-python-1.png "Figure 4: The first thirty partial sums of 1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots. The sums of an even number of terms (round dots) go up. The sums of an odd number (triangles) go down. Both converge to {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}} (dashed line). ")
> >
> > Figure 4: The first thirty [partial sums](algebra-polynomials.llms.md#def-partial-sum) of $1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots$. The [sums](algebra-sums.llms.md#def-summation) of an even number of terms (round dots) go up. The sums of an odd number (triangles) go down. Both [converge](algebra-polynomials.llms.md#def-convergent-sequence) to ${\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}$ (dashed [line](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane)).

# Definitions on this page

- [Definition 1 (Convergent series)](#def-convergent-series)
- [Definition 2 (Absolutely convergent series)](#def-absolutely-convergent)
- [Definition 3 (Conditionally convergent series)](#def-conditionally-convergent)

Back to top

## References

\[1\]

Wikipedia contributors, “Convergent series — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Convergent_series>

\[2\]

Wiktionary contributors, “Convergent series — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/convergent_series>

\[3\]

Wikipedia contributors, “Harmonic series (mathematics) — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Harmonic_series_(mathematics)>

\[4\]

Wikipedia contributors, “Direct comparison test — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Direct_comparison_test>

\[5\]

Wikipedia contributors, “Absolute convergence — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Absolute_convergence>

\[6\]

Wiktionary contributors, “Absolutely convergent — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/absolutely_convergent>

\[7\]

Wikipedia contributors, “Conditional convergence — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Conditional_convergence>

\[8\]

Wiktionary contributors, “Conditionally convergent — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/conditionally_convergent>
