# Monotone Sequences and Subsequences

Code

Published

Last modified: 2027-01-02 02:14:11 (PST)

# 1 Monotone sequences

> **NOTE:**
>
> **Definition 1 (Non-increasing sequence)** A [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) $a_1, a_2, \ldots$ of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) is **non-increasing** if each term is at most as large as the one before it [\[1\]](#ref-wikipedia_sequence), [\[2\]](#ref-wiktionary_nonincreasing):
>
> $$a_{n+1} \le a_n \quad \text{for every } n \in {\mathbb{Z}_{> 0}}
> \tag{1}$$

> **NOTE:**
>
> **Definition 2 (Monotone sequence)**
>
> A [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) is **monotone** if it is [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing) or [non-increasing](#def-non-increasing) [\[1\]](#ref-wikipedia_sequence), [\[3\]](#ref-wiktionary_monotonic).

> **NOTE:**
>
> **Example 1 (Two monotone sequences and one that is not)** [Figure 1](#fig-monotone-sequence) shows three [sequences](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence):
>
> - $a_n = 1 - \frac{1}{n}$ is [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing).
> - $a_n = \frac{1}{n}$ is [non-increasing](#def-non-increasing).
> - $a_n = \frac{(-1)^n}{n}$ is not [monotone](#def-monotone-sequence). Its first three terms are $-1$, $\frac{1}{2}$, and $-\frac{1}{3}$, which go up and then down.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > kinds <- c(
> >   "non-decreasing",
> >   "non-increasing",
> >   "not monotone"
> > )
> > sequence_terms <- tidyr::expand_grid(
> >   kind = kinds,
> >   index = 1:12
> > ) |>
> >   dplyr::mutate(
> >     kind = factor(kind, levels = kinds),
> >     term = dplyr::case_when(
> >       kind == "non-decreasing" ~ 1 - 1 / index,
> >       kind == "non-increasing" ~ 1 / index,
> >       .default = (-1)^index / index
> >     )
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Index, n",
> >     term = "Term of the sequence"
> >   )
> >
> > index_ticks <- c(4, 8, 12)
> > sequence_terms |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = term
> >   ) +
> >   ggplot2::geom_point(colour = "#0072B2") +
> >   ggplot2::scale_x_continuous(breaks = index_ticks) +
> >   ggplot2::facet_wrap("kind")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > indices = range(1, 13)
> > sequences = {
> >     "non-decreasing": [1 - 1 / n for n in indices],
> >     "non-increasing": [1 / n for n in indices],
> >     "not monotone": [(-1) ** n / n for n in indices],
> > }
> >
> > fig, axes = plt.subplots(
> >     ncols=3, sharey=True, figsize=(7, 3), layout="constrained"
> > )
> > panels = sequences.items()
> > for ax, (kind, terms) in zip(axes, panels, strict=True):
> >     ax.plot(indices, terms, "o", color="#0072B2")
> >     ax.set_title(kind)
> >     ax.set_xlabel("Index, n")
> >     ax.set_xticks([4, 8, 12])
> > axes[0].set_ylabel("Term of the sequence")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Three panels of dots for n from 1 to 12. In the first, the dots rise from 0 toward 1. In the second, they fall from 1 toward 0. In the third, they jump between negative and positive values that shrink toward 0.](algebra-sequences_files/figure-html/monotone-sequence-r-1.png)](algebra-sequences_files/figure-html/monotone-sequence-r-1.png "Figure 1: The first twelve terms of 1 - \frac{1}{n} (left), \frac{1}{n} (middle), and \frac{(-1)^n}{n} (right). The first two sequences are monotone, and the third is not. The horizontal axis is labeled at every fourth index, because more labels would overlap.")
> >
> > ## Python
> >
> > [![Three panels of dots for n from 1 to 12. In the first, the dots rise from 0 toward 1. In the second, they fall from 1 toward 0. In the third, they jump between negative and positive values that shrink toward 0.](algebra-sequences_files/figure-html/monotone-sequence-python-1.png)](algebra-sequences_files/figure-html/monotone-sequence-python-1.png "Figure 1: The first twelve terms of 1 - \frac{1}{n} (left), \frac{1}{n} (middle), and \frac{(-1)^n}{n} (right). The first two sequences are monotone, and the third is not. The horizontal axis is labeled at every fourth index, because more labels would overlap.")
> >
> > Figure 1: The first twelve terms of $1 - \frac{1}{n}$ (left), $\frac{1}{n}$ (middle), and $\frac{(-1)^n}{n}$ (right). The first two [sequences](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) are [monotone](#def-monotone-sequence), and the third is not. The horizontal axis is labeled at every fourth [index](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set), because more labels would overlap.

> **NOTE:**
>
> **Theorem 1 (Monotone convergence theorem: a bounded monotone sequence converges)** Let $(a_n)$ be a [bounded](algebra-convexity.llms.md#def-bounded) [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) [\[4\]](#ref-wikipedia_monotone_convergence_theorem).
>
> - If $(a_n)$ is [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing), it [converges](algebra-polynomials.llms.md#def-convergent-sequence) to the [supremum](algebra-convexity.llms.md#def-supremum) of its terms:
>
>   $$\lim_{n \to \infty} a_n = \sup \mathopen{}\left\{a_n : n \in {\mathbb{Z}_{> 0}}\right\}\mathclose{}
>   \tag{2}$$
>
> - If $(a_n)$ is [non-increasing](#def-non-increasing), it converges to the [infimum](algebra-convexity.llms.md#def-infimum) of its terms:
>
>   $$\lim_{n \to \infty} a_n = \inf \mathopen{}\left\{a_n : n \in {\mathbb{Z}_{> 0}}\right\}\mathclose{}
>   \tag{3}$$

> **NOTE:**
>
> *Proof*. Suppose first that $(a_n)$ is [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing). Its terms form a nonempty [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) that is [bounded above](algebra-convexity.llms.md#def-bounded-above), so they have a [supremum](algebra-convexity.llms.md#def-supremum) $L$. Let $\varepsilon> 0$. The supremum is the smallest [upper bound](algebra-convexity.llms.md#def-upper-bound) of the terms, so the smaller number $L - \varepsilon$ is not an upper bound, and some term $a_N$ is larger than $L - \varepsilon$. For every $n \ge N$:
>
> $$\begin{aligned}
> L - \varepsilon
> &< a_N
> && \text{(choice of } N \text{)} \\
> &\le a_n
> && \text{(the terms never go down)} \\
> &\le L
> && \text{(} L \text{ is an upper bound)}
> \end{aligned}
> \tag{4}$$
>
> So $\mathopen{}\left|a_n - L\right|\mathclose{} < \varepsilon$ for every $n \ge N$. By the definition of a [limit](algebra-polynomials.llms.md#def-sequence-limit), the [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) [converges](algebra-polynomials.llms.md#def-convergent-sequence) to $L$.
>
> Now suppose that $(a_n)$ is [non-increasing](#def-non-increasing). The [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) $(-a_n)$ is non-decreasing and [bounded](algebra-convexity.llms.md#def-bounded), so it [converges](algebra-polynomials.llms.md#def-convergent-sequence) to the supremum $M$ of its terms. For every $n$, $\mathopen{}\left|a_n - (-M)\right|\mathclose{} = \mathopen{}\left|(-a_n) - M\right|\mathclose{}$, so $(a_n)$ converges to $-M$. [Negating both sides of an inequality reverses it](algebra-basics.llms.md#thm-neg-ineq), so $-M$ is the largest [lower bound](algebra-convexity.llms.md#def-lower-bound) of the terms $a_n$, which is their [infimum](algebra-convexity.llms.md#def-infimum).

> **NOTE:**
>
> **Example 2 (The sum of the reciprocals of the squares converges)** Let $s_n$ be the [partial sums](algebra-polynomials.llms.md#def-partial-sum) of the [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) $\frac{1}{i^2}$:
>
> $$s_n \stackrel{\text{def}}{=}\sum_{i=1}^n\frac{1}{i^2}
> \tag{5}$$
>
> Each step adds a positive term, so $(s_n)$ is [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing), and every $s_n$ is at least $s_1 = 1$. For $i \ge 2$, the term $\frac{1}{i^2}$ is less than $\frac{1}{i - 1} - \frac{1}{i}$:
>
> $$\begin{aligned}
> \frac{1}{i^2}
> &< \frac{1}{i (i - 1)}
> && \text{(smaller denominator)} \\
> &= \frac{i - (i - 1)}{i (i - 1)}
> && \text{(} i - (i - 1) = 1 \text{)} \\
> &= \frac{1}{i - 1} - \frac{1}{i}
> && \text{(split the fraction)}
> \end{aligned}
> \tag{6}$$
>
> Putting $\frac{1}{i - 1} - \frac{1}{i}$ in place of each term after the first gives an [upper bound](algebra-convexity.llms.md#def-upper-bound):
>
> $$s_n \le 1 + \mathopen{}\left(\frac{1}{1} - \frac{1}{2}\right)\mathclose{} + \cdots + \mathopen{}\left(\frac{1}{n - 1} - \frac{1}{n}\right)\mathclose{}
> \tag{7}$$
>
> The right-hand side adds each of $\frac{1}{2}, \ldots, \frac{1}{n - 1}$ once and subtracts it once, so only $\frac{1}{1}$ and $\frac{1}{n}$ remain:
>
> $$s_n \le 1 + 1 - \frac{1}{n}
> \tag{8}$$
>
> Since $\frac{1}{n} > 0$, every $s_n$ is less than $2$. So $(s_n)$ is [bounded](algebra-convexity.llms.md#def-bounded), and [it converges](#thm-monotone-convergence). [That theorem](#thm-monotone-convergence) does not give a [formula](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-closed-form-expression) for the [limit](algebra-polynomials.llms.md#def-sequence-limit). Euler found that it is $\frac{\pi^2}{6} \approx 1.645$ [\[5\]](#ref-wikipedia_basel_problem). [Figure 2](#fig-monotone-convergence) shows the partial sums approaching it.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > partial_sums <- tibble::tibble(index = 1:30) |>
> >   dplyr::mutate(
> >     term = 1 / index^2,
> >     partial_sum = cumsum(term)
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Number of terms, n",
> >     partial_sum = "Partial sum"
> >   )
> >
> > partial_sums |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = partial_sum
> >   ) +
> >   ggplot2::geom_hline(
> >     yintercept = pi^2 / 6,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_hline(
> >     yintercept = 2,
> >     linetype = "dotted"
> >   ) +
> >   ggplot2::geom_point(colour = "#0072B2")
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
> > indices = range(1, 31)
> > terms = [1 / i**2 for i in indices]
> > running_sums = itertools.accumulate(terms)
> > partial_sums = list(running_sums)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.axhline(math.pi**2 / 6, linestyle="--", color="black")
> > ax.axhline(2, linestyle=":", color="black")
> > ax.plot(indices, partial_sums, "o", color="#0072B2")
> > ax.set_xlabel("Number of terms, n")
> > ax.set_ylabel("Partial sum")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Dots for n from 1 to 30 rise from 1, quickly at first and then slowly, and stay below a dashed line at 1.645. A dotted line at 2 lies above both.](algebra-sequences_files/figure-html/monotone-convergence-r-3.png)](algebra-sequences_files/figure-html/monotone-convergence-r-3.png "Figure 2: The first thirty partial sums of \frac{1}{i^2} (dots). They never go down and stay below the upper bound 2 (dotted line),  so they converge. The dashed line is their limit, \frac{\pi^2}{6}.")
> >
> > ## Python
> >
> > [![Dots for n from 1 to 30 rise from 1, quickly at first and then slowly, and stay below a dashed line at 1.645. A dotted line at 2 lies above both.](algebra-sequences_files/figure-html/monotone-convergence-python-1.png)](algebra-sequences_files/figure-html/monotone-convergence-python-1.png "Figure 2: The first thirty partial sums of \frac{1}{i^2} (dots). They never go down and stay below the upper bound 2 (dotted line),  so they converge. The dashed line is their limit, \frac{\pi^2}{6}.")
> >
> > Figure 2: The first thirty [partial sums](algebra-polynomials.llms.md#def-partial-sum) of $\frac{1}{i^2}$ (dots). They never go down and stay below the [upper bound](algebra-convexity.llms.md#def-upper-bound) $2$ (dotted [line](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane)), so they [converge](algebra-polynomials.llms.md#def-convergent-sequence). The dashed line is their [limit](algebra-polynomials.llms.md#def-sequence-limit), $\frac{\pi^2}{6}$.

# 2 Convergent subsequences

> **NOTE:**
>
> **Definition 3 (Subsequence)** Let $a_1, a_2, \ldots$ be a [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence), and let $n_1, n_2, \ldots$ be [positive integers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-positive-integer) with $n_k < n_{k+1}$ for every $k$. The **subsequence** of $(a_n)$ with [indices](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set) $n_1, n_2, \ldots$ is the sequence of the terms with those indices, in the same order [\[6\]](#ref-wikipedia_subsequence), [\[7\]](#ref-wiktionary_subsequence):
>
> $$(a_{n_k}) \stackrel{\text{def}}{=}a_{n_1}, a_{n_2}, a_{n_3}, \ldots
> \tag{9}$$

> **NOTE:**
>
> **Example 3 (The even-numbered terms)** Let $a_n = \frac{1}{n}$. The [indices](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set) $n_k = 2k$ give the [subsequence](#def-subsequence) of its even-numbered terms:
>
> $$(a_{n_k}) = \frac{1}{2}, \frac{1}{4}, \frac{1}{6}, \ldots
> \tag{10}$$
>
> [Figure 3](#fig-subsequence) marks them.
>
> The list $\frac{1}{4}, \frac{1}{2}, \frac{1}{6}, \ldots$ is not a subsequence of $(a_n)$, because its first two terms are in the opposite order.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > marked_terms <- tibble::tibble(index = 1:16) |>
> >   dplyr::mutate(
> >     term = 1 / index,
> >     kind = dplyr::if_else(
> >       index %% 2 == 0,
> >       "in the subsequence",
> >       "not in the subsequence"
> >     )
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Index, n",
> >     term = "Term of the sequence",
> >     kind = "Terms"
> >   )
> >
> > term_colours <- c("#0072B2", "#D55E00")
> > marked_terms |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = term,
> >     colour = kind,
> >     shape = kind
> >   ) +
> >   ggplot2::geom_point(size = 2) +
> >   ggplot2::scale_colour_manual(values = term_colours) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > even_indices = range(2, 17, 2)
> > odd_indices = range(1, 16, 2)
> > even_terms = [1 / n for n in even_indices]
> > odd_terms = [1 / n for n in odd_indices]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.plot(
> >     even_indices, even_terms, "o", color="#0072B2", label="in the subsequence"
> > )
> > ax.plot(
> >     odd_indices,
> >     odd_terms,
> >     "^",
> >     color="#D55E00",
> >     label="not in the subsequence",
> > )
> > ax.set_xlabel("Index, n")
> > ax.set_ylabel("Term of the sequence")
> > fig.legend(loc="outside lower center", ncols=2, title="Terms")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Terms 1/n for n from 1 to 16, falling from 1 toward 0. The even-numbered terms, drawn as round dots, are the subsequence. The odd-numbered terms are triangles.](algebra-sequences_files/figure-html/subsequence-r-3.png)](algebra-sequences_files/figure-html/subsequence-r-3.png "Figure 3: The first 16 terms of \frac{1}{n}. The round dots are the even-numbered terms, which form a subsequence.")
> >
> > ## Python
> >
> > [![Terms 1/n for n from 1 to 16, falling from 1 toward 0. The even-numbered terms, drawn as round dots, are the subsequence. The odd-numbered terms are triangles.](algebra-sequences_files/figure-html/subsequence-python-1.png)](algebra-sequences_files/figure-html/subsequence-python-1.png "Figure 3: The first 16 terms of \frac{1}{n}. The round dots are the even-numbered terms, which form a subsequence.")
> >
> > Figure 3: The first 16 terms of $\frac{1}{n}$. The round dots are the even-numbered terms, which form a [subsequence](#def-subsequence).

> **NOTE:**
>
> **Lemma 1 (Every sequence of real numbers has a monotone subsequence)** Let $(a_n)$ be a [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). Then there are [positive integers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-positive-integer) $n_1, n_2, \ldots$ with $n_k < n_{k+1}$ for every $k$, and whose [subsequence](#def-subsequence) is [monotone](#def-monotone-sequence) [\[8\]](#ref-wikipedia_bolzano_weierstrass_theorem):
>
> $$\begin{aligned}
> a_{n_1} \ge a_{n_2} \ge a_{n_3} \ge \cdots
> &\quad \text{or} \\
> a_{n_1} \le a_{n_2} \le a_{n_3} \le \cdots
> \end{aligned}
> \tag{11}$$

> **NOTE:**
>
> *Proof*. Say that the [index](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-index-set) $n$ is a *peak* if no later term is larger: $a_n \ge a_m$ for every $m > n$.
>
> - **Infinitely many peaks.** Let $n_1, n_2, \ldots$ be the peaks in increasing order. Each $n_k$ is a peak and $n_{k+1}$ comes later, so the term $a_{n_{k+1}}$ is at most as large as $a_{n_k}$. The [subsequence](#def-subsequence) $(a_{n_k})$ is [non-increasing](#def-non-increasing).
> - **[Finitely many](https://morrison-lab.github.io/mcs/chapters/cardinality.html#def-finite-set) peaks, or none.** Let $n_1$ be an index after the last peak. It is not a peak, so a later index $n_2$ has $a_{n_2} > a_{n_1}$. The index $n_2$ also comes after the last peak, so a later index $n_3$ has $a_{n_3} > a_{n_2}$. Going on in this way gives a [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing) subsequence.

> **NOTE:**
>
> **Example 4 (The peaks of an alternating sequence)** Let $a_n = \frac{(-1)^n}{n}$. [Figure 4](#fig-peaks) marks the peaks from [the proof](#lem-monotone-subsequence):
>
> - When $n$ is even, $a_n = \frac{1}{n}$. Every later term is smaller, so $n$ is a peak.
> - When $n$ is odd, $a_n = -\frac{1}{n}$. The next term is positive, so $n$ is not a peak.
>
> There are infinitely many peaks, $2, 4, 6, \ldots$, and the terms there are a [non-increasing](#def-non-increasing) [subsequence](#def-subsequence):
>
> $$(a_{n_k}) = \frac{1}{2}, \frac{1}{4}, \frac{1}{6}, \ldots
> \tag{12}$$
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > marked_terms <- tibble::tibble(index = 1:16) |>
> >   dplyr::mutate(
> >     term = (-1)^index / index,
> >     kind = dplyr::if_else(
> >       index %% 2 == 0,
> >       "peak",
> >       "not a peak"
> >     )
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Index, n",
> >     term = "Term of the sequence",
> >     kind = "Terms"
> >   )
> >
> > term_colours <- c("#0072B2", "#D55E00")
> > marked_terms |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = term,
> >     colour = kind,
> >     shape = kind
> >   ) +
> >   ggplot2::geom_point(size = 2) +
> >   ggplot2::scale_colour_manual(values = term_colours) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > even_indices = range(2, 17, 2)
> > odd_indices = range(1, 16, 2)
> > even_terms = [1 / n for n in even_indices]
> > odd_terms = [-1 / n for n in odd_indices]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.plot(even_indices, even_terms, "^", color="#D55E00", label="peak")
> > ax.plot(odd_indices, odd_terms, "o", color="#0072B2", label="not a peak")
> > ax.set_xlabel("Index, n")
> > ax.set_ylabel("Term of the sequence")
> > fig.legend(loc="outside lower center", ncols=2, title="Terms")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Terms for n from 1 to 16. The peaks, drawn as triangles, are the positive terms at even n, and fall from 1/2 toward 0. The other terms, drawn as round dots, are negative and rise from minus 1 toward 0.](algebra-sequences_files/figure-html/peaks-r-3.png)](algebra-sequences_files/figure-html/peaks-r-3.png "Figure 4: The first 16 terms of \frac{(-1)^n}{n}. No term to the right of a triangle is higher than it, so the triangles mark the peaks.")
> >
> > ## Python
> >
> > [![Terms for n from 1 to 16. The peaks, drawn as triangles, are the positive terms at even n, and fall from 1/2 toward 0. The other terms, drawn as round dots, are negative and rise from minus 1 toward 0.](algebra-sequences_files/figure-html/peaks-python-1.png)](algebra-sequences_files/figure-html/peaks-python-1.png "Figure 4: The first 16 terms of \frac{(-1)^n}{n}. No term to the right of a triangle is higher than it, so the triangles mark the peaks.")
> >
> > Figure 4: The first 16 terms of $\frac{(-1)^n}{n}$. No term to the right of a triangle is higher than it, so the triangles mark the peaks.

> **NOTE:**
>
> **Theorem 2 (Bolzano–Weierstrass theorem: a bounded sequence has a convergent subsequence)** Let $(a_n)$ be a [bounded](algebra-convexity.llms.md#def-bounded) [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). Then there are [positive integers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-positive-integer) $n_1, n_2, \ldots$ with $n_k < n_{k+1}$ for every $k$, and a real number $L$ such that the [subsequence](#def-subsequence) $(a_{n_k})$ [converges](algebra-polynomials.llms.md#def-convergent-sequence) to $L$ [\[8\]](#ref-wikipedia_bolzano_weierstrass_theorem):
>
> $$\lim_{k \to \infty} a_{n_k} = L
> \tag{13}$$

> **NOTE:**
>
> *Proof*. [The sequence has a monotone subsequence](#lem-monotone-subsequence). The terms of that [subsequence](#def-subsequence) are terms of $(a_n)$, so the subsequence is [bounded](algebra-convexity.llms.md#def-bounded) too. [A bounded monotone sequence converges](#thm-monotone-convergence), so the subsequence [converges](algebra-polynomials.llms.md#def-convergent-sequence).

> **NOTE:**
>
> **Example 5 (A sequence with two limits inside it)** Let $a_n = (-1)^n \mathopen{}\left(1 + \frac{1}{n}\right)\mathclose{}$. Every term lies between $-2$ and $2$, so the [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) is [bounded](algebra-convexity.llms.md#def-bounded). It [diverges](algebra-polynomials.llms.md#def-divergent-sequence), because its terms keep jumping between numbers above $1$ and numbers below $-1$.
>
> [It still has a convergent subsequence](#thm-bolzano-weierstrass). [Figure 5](#fig-bolzano-weierstrass) shows two:
>
> - The even-numbered terms are the numbers $1 + \frac{1}{2k}$. They are [non-increasing](#def-non-increasing) and [converge](algebra-polynomials.llms.md#def-convergent-sequence) to $1$.
> - The odd-numbered terms are the numbers $-1 - \frac{1}{2k - 1}$. They are [non-decreasing](algebra-polynomials.llms.md#def-non-decreasing) and converge to $-1$.
>
> So different [subsequences](#def-subsequence) can have different [limits](algebra-polynomials.llms.md#def-sequence-limit).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > jumping_terms <- tibble::tibble(index = 1:24) |>
> >   dplyr::mutate(
> >     term = (-1)^index * (1 + 1 / index),
> >     parity = dplyr::if_else(
> >       index %% 2 == 0,
> >       "even-numbered",
> >       "odd-numbered"
> >     )
> >   ) |>
> >   labelled::set_variable_labels(
> >     index = "Index, n",
> >     term = "Term of the sequence",
> >     parity = "Terms"
> >   )
> >
> > limits <- c(-1, 1)
> > term_colours <- c("#0072B2", "#D55E00")
> > jumping_terms |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = index,
> >     y = term,
> >     colour = parity,
> >     shape = parity
> >   ) +
> >   ggplot2::geom_hline(
> >     yintercept = limits,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_point(size = 2) +
> >   ggplot2::scale_colour_manual(values = term_colours) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > even_indices = range(2, 25, 2)
> > odd_indices = range(1, 24, 2)
> > even_terms = [1 + 1 / n for n in even_indices]
> > odd_terms = [-1 - 1 / n for n in odd_indices]
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > ax.axhline(1, linestyle="--", color="black")
> > ax.axhline(-1, linestyle="--", color="black")
> > ax.plot(
> >     even_indices, even_terms, "o", color="#0072B2", label="even-numbered"
> > )
> > ax.plot(odd_indices, odd_terms, "^", color="#D55E00", label="odd-numbered")
> > ax.set_xlabel("Index, n")
> > ax.set_ylabel("Term of the sequence")
> > fig.legend(loc="outside lower center", ncols=2, title="Terms")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Terms for n from 1 to 24. The even-numbered terms, drawn as round dots, fall from 1.5 toward a dashed line at 1. The odd-numbered terms, drawn as triangles, rise from minus 2 toward a dashed line at minus 1.](algebra-sequences_files/figure-html/bolzano-weierstrass-r-3.png)](algebra-sequences_files/figure-html/bolzano-weierstrass-r-3.png "Figure 5: The first 24 terms of (-1)^n \mathopen{}\left(1 + \frac{1}{n}\right)\mathclose{}. The sequence diverges, but its even-numbered terms (round dots) converge to 1 and its odd-numbered terms (triangles) converge to -1. The dashed lines are the two limits. ")
> >
> > ## Python
> >
> > [![Terms for n from 1 to 24. The even-numbered terms, drawn as round dots, fall from 1.5 toward a dashed line at 1. The odd-numbered terms, drawn as triangles, rise from minus 2 toward a dashed line at minus 1.](algebra-sequences_files/figure-html/bolzano-weierstrass-python-1.png)](algebra-sequences_files/figure-html/bolzano-weierstrass-python-1.png "Figure 5: The first 24 terms of (-1)^n \mathopen{}\left(1 + \frac{1}{n}\right)\mathclose{}. The sequence diverges, but its even-numbered terms (round dots) converge to 1 and its odd-numbered terms (triangles) converge to -1. The dashed lines are the two limits. ")
> >
> > Figure 5: The first 24 terms of $(-1)^n \mathopen{}\left(1 + \frac{1}{n}\right)\mathclose{}$. The [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) [diverges](algebra-polynomials.llms.md#def-divergent-sequence), but its even-numbered terms (round dots) [converge](algebra-polynomials.llms.md#def-convergent-sequence) to $1$ and its odd-numbered terms (triangles) converge to $-1$. The dashed [lines](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane) are the two [limits](algebra-polynomials.llms.md#def-sequence-limit).

# Definitions on this page

- [Definition 1 (Non-increasing sequence)](#def-non-increasing)
- [Definition 2 (Monotone sequence)](#def-monotone-sequence)
- [Definition 3 (Subsequence)](#def-subsequence)

Back to top

## References

\[1\]

Wikipedia contributors, “Sequence — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Sequence>

\[2\]

Wiktionary contributors, “Nonincreasing — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/nonincreasing>

\[3\]

Wiktionary contributors, “Monotonic — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/monotonic>

\[4\]

Wikipedia contributors, “Monotone convergence theorem — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Monotone_convergence_theorem>

\[5\]

Wikipedia contributors, “Basel problem — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Basel_problem>

\[6\]

Wikipedia contributors, “Subsequence — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Subsequence>

\[7\]

Wiktionary contributors, “Subsequence — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/subsequence>

\[8\]

Wikipedia contributors, “Bolzano–Weierstrass theorem — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Bolzano%E2%80%93Weierstrass_theorem>
