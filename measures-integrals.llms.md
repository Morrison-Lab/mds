# Measurable Functions and Integrals

Code

Published

Last modified: 2027-01-01 19:25:05 (PST)

# 1 Measurable functions

> **NOTE:**
>
> **Definition 1 (Measurable function)** Let $(S, \mathcal{S})$ be a [measurable space](measures-measure-spaces.llms.md#def-measurable-space). A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : S \to \mathbb{R}$ is **measurable** (with respect to $\mathcal{S}$) [\[1\]](#ref-wikipedia_measurable_function) if, for every real number $c$, the set of elements where $f$ is at most $c$ is measurable:
>
> $${\mathopen{}\left\{s \in S : f(s) \le c\right\}\mathclose{}} \in \mathcal{S}$$

> **NOTE:**
>
> *Remark 1* (Measurable functions in general). Other sources define a function $f : S \to T$ between measurable spaces $(S, \mathcal{S})$ and $(T, \mathcal{T})$ to be measurable when ${\mathopen{}\left\{s \in S : f(s) \in B\right\}\mathclose{}} \in \mathcal{S}$ for every $B \in \mathcal{T}$. For $T = \mathbb{R}$ with the [Borel](measures-sigma-algebras.llms.md#def-borel-sigma-algebra) $\sigma$-algebra, [Definition 1](#def-measurable-function) is equivalent to that definition [\[1\]](#ref-wikipedia_measurable_function). For example, with $B = (-\infty, c]$, the general definition requires ${\mathopen{}\left\{s \in S : f(s) \le c\right\}\mathclose{}} \in \mathcal{S}$, which is the condition in [Definition 1](#def-measurable-function).

> **NOTE:**
>
> **Example 1 (Measurable and not measurable)** On the die rolls $D$, take the $\sigma$-algebra $\mathcal{S}= {\mathopen{}\left\{\emptyset, {\mathopen{}\left\{2, 4, 6\right\}\mathclose{}}, {\mathopen{}\left\{1, 3, 5\right\}\mathclose{}}, D\right\}\mathclose{}}$ of [Example 1 in Sigma-Algebras](measures-sigma-algebras.llms.md#exm-sigma-algebra).
>
> - Let $f(x) = 1$ for even $x$ and $f(x) = 0$ for odd $x$. The set ${\mathopen{}\left\{x \in D : f(x) \le c\right\}\mathclose{}}$ is $\emptyset$ when $c < 0$, ${\mathopen{}\left\{1, 3, 5\right\}\mathclose{}}$ when $0 \le c < 1$, and $D$ when $c \ge 1$. All three are in $\mathcal{S}$, so $f$ is measurable.
> - Let $g(x) = x$. Then ${\mathopen{}\left\{x \in D : g(x) \le 1\right\}\mathclose{}} = {\mathopen{}\left\{1\right\}\mathclose{}}$, which is not in $\mathcal{S}$, so $g$ is not measurable.
>
> With the $\sigma$-algebra of all subsets of $D$ instead, every set ${\mathopen{}\left\{x \in D : g(x) \le c\right\}\mathclose{}}$ is a subset of $D$, so every function $D \to \mathbb{R}$, including $g$, is measurable.
>
> [Figure 1](#fig-measurable-function) draws $f$ and $g$, each with one value of $c$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > mfd_rolls_pf <- 1:6
> > mfd_even_pf <- as.numeric(mfd_rolls_pf %% 2 == 0)
> > mfd_f_pf <- tibble::tibble(
> >   x = mfd_rolls_pf,
> >   y = mfd_even_pf,
> >   cutoff = 0.5,
> >   panel = "f, with c = 0.5"
> > )
> > mfd_g_pf <- tibble::tibble(
> >   x = mfd_rolls_pf,
> >   y = mfd_rolls_pf,
> >   cutoff = 1,
> >   panel = "g, with c = 1"
> > )
> > mfd_dots_pf <- mfd_f_pf |>
> >   dplyr::bind_rows(mfd_g_pf) |>
> >   dplyr::mutate(set = dplyr::if_else(y <= cutoff, "at most c", "above c"))
> > mfd_aes_pf <- ggplot2::aes(
> >   x = x,
> >   y = y,
> >   colour = set,
> >   shape = set
> > )
> > mfd_x_label <- "Die roll"
> > mfd_y_label <- "Value of the function"
> > mfd_set_label <- "Value"
> > mfd_colours_pf <- c(
> >   "at most c" = "#D55E00",
> >   "above c" = "#0072B2"
> > )
> > mfd_cutoff_pf <- ggplot2::aes(yintercept = cutoff)
> > mfd_dots_pf |>
> >   ggplot2::ggplot() +
> >   mfd_aes_pf +
> >   ggplot2::geom_hline(
> >     mapping = mfd_cutoff_pf,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::facet_wrap("panel", scales = "free_y") +
> >   ggplot2::scale_colour_manual(values = mfd_colours_pf) +
> >   ggplot2::labs(
> >     x = mfd_x_label,
> >     y = mfd_y_label,
> >     colour = mfd_set_label,
> >     shape = mfd_set_label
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
> > mfd_rolls_pf = np.arange(1, 7)
> > mfd_even_pf = (mfd_rolls_pf % 2 == 0).astype(float)
> > mfd_panels_pf = [
> >     ("f, with c = 0.5", mfd_even_pf, 0.5),
> >     ("g, with c = 1", mfd_rolls_pf, 1),
> > ]
> > fig, axes = plt.subplots(1, 2, figsize=(7, 3.5), layout="constrained")
> > for ax, (title, y, cutoff) in zip(axes, mfd_panels_pf, strict=True):
> >     low = y <= cutoff
> >     above, = ax.plot(mfd_rolls_pf[~low], y[~low], "o", color="#0072B2")
> >     at_most, = ax.plot(mfd_rolls_pf[low], y[low], "^", color="#D55E00")
> >     line = ax.axhline(cutoff, linestyle="dashed", color="black", zorder=0)
> >     title_text = ax.set_title(title)
> >     x_label = ax.set_xlabel("Die roll")
> > legend = fig.legend([above, at_most], ["above c", "at most c"],
> >                     title="Value", loc="outside lower center", ncols=2)
> > y_label = axes[0].set_ylabel("Value of the function")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two side-by-side dot plots over the die rolls 1 to 6. In the left plot, f is 0 at 1, 3, and 5 and is 1 at 2, 4, and 6. A dashed line at height 0.5 has the three odd rolls below it, as vermilion triangles. In the right plot, g(x) is x, so the dots rise along a diagonal. A dashed line at height 1 passes through the only vermilion triangle, at roll 1.](measures-integrals_files/figure-html/measurable-function-r-1.png)](measures-integrals_files/figure-html/measurable-function-r-1.png "Figure 1: Two functions on the die rolls, from Example 1. The triangles mark the rolls where the function is at most the height of the dashed line. On the left they are the three odd rolls, which form a measurable set. On the right only the roll 1 is a triangle. The set that holds this roll alone is not a measurable set, so the function on the right is not measurable.")
> >
> > ## Python
> >
> > [![Two side-by-side dot plots over the die rolls 1 to 6. In the left plot, f is 0 at 1, 3, and 5 and is 1 at 2, 4, and 6. A dashed line at height 0.5 has the three odd rolls below it, as vermilion triangles. In the right plot, g(x) is x, so the dots rise along a diagonal. A dashed line at height 1 passes through the only vermilion triangle, at roll 1.](measures-integrals_files/figure-html/measurable-function-python-1.png)](measures-integrals_files/figure-html/measurable-function-python-1.png "Figure 1: Two functions on the die rolls, from Example 1. The triangles mark the rolls where the function is at most the height of the dashed line. On the left they are the three odd rolls, which form a measurable set. On the right only the roll 1 is a triangle. The set that holds this roll alone is not a measurable set, so the function on the right is not measurable.")
> >
> > Figure 1: Two [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) on the die rolls, from [Example 1](#exm-measurable-function). The triangles mark the rolls where the function is at most the height of the dashed line. On the left they are the three odd rolls, which form a [measurable set](measures-measure-spaces.llms.md#def-measurable-space). On the right only the roll 1 is a triangle. The [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) that holds this roll alone is not a [measurable set](measures-measure-spaces.llms.md#def-measurable-space), so the function on the right is not [measurable](#def-measurable-function).

# 2 Integrals of non-negative functions

> **NOTE:**
>
> **Definition 2 (Integral of a non-negative function)**
>
> Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space), and let $f : S \to [0, \infty)$ be [measurable](#def-measurable-function). The **integral** of $f$ with respect to $\mu$ is [\[2\]](#ref-wikipedia_lebesgue_integration)
>
> $$\int_S f \, d\mu\stackrel{\text{def}}{=}
> \sup {\mathopen{}\left\{\sum_{i=1}^n\mathopen{}\left(\inf_{s \in A_i} f(s)\right)\mathclose{} \mu(A_i)\right\}\mathclose{}}$$
>
> where the [supremum](algebra-convexity.llms.md#def-supremum) is over all ways of writing $S$ as the union of finitely many nonempty [pairwise disjoint](https://morrison-lab.github.io/mcs/sets.html#def-pairwise-disjoint) [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) $A_1, \ldots, A_n$ in $\mathcal{S}$, and each $\inf_{s \in A_i} f(s)$ is the [infimum](algebra-convexity.llms.md#def-infimum) of the values of $f$ on $A_i$. In the sums, $0 \cdot \infty \stackrel{\text{def}}{=}0$, and $x \cdot \infty \stackrel{\text{def}}{=}\infty$ for $x > 0$; the supremum is $\infty$ if some sum is $\infty$. The integral is also written $\int_S f(s) \, d\mu(s)$.
>
> [\[3, Sec. 15\]](#ref-billingsley1995probability)

> **NOTE:**
>
> *Remark 2* (Each sum is a lower estimate). Each sum in [Definition 2](#def-integral-nonneg) splits $S$ into pieces and weights each piece $A_i$ by the smallest value $f$ approaches on it, so each sum is at most the integral. For Lebesgue measure on a closed interval $[a, b]$ and a function $f \ge 0$ that has a [Riemann integral](calculus-integration.llms.md#def-riemann-integral) on $[a, b]$, the two integrals agree: $\int_{[a, b]} f \, d\lambda= \int_a^b f(x) \, dx$ [\[2\]](#ref-wikipedia_lebesgue_integration).

> **NOTE:**
>
> **Example 2 (Integrals with respect to counting measure)** Let $\mu$ be the counting measure on the die rolls $D$, and let $g : D \to [0, \infty)$. Every function on $D$ is measurable ([Example 1](#exm-measurable-function)).
>
> *The integral is the sum of the values.* For any split of $D$ into nonempty pairwise disjoint sets $A_1, \ldots, A_n$:
>
> $$\begin{aligned}
> \sum_{i=1}^n\mathopen{}\left(\inf_{x \in A_i} g(x)\right)\mathclose{} \mu(A_i)
> &= \sum_{i=1}^n\sum_{x \in A_i} \inf_{y \in A_i} g(y)
> && \text{(} \mu(A_i) \text{ counts the elements of } A_i \text{)} \\
> &\le \sum_{i=1}^n\sum_{x \in A_i} g(x)
> && \text{(an infimum is at most each value)} \\
> &= \sum_{x \in D} g(x)
> && \text{(each } x \in D \text{ is in exactly one } A_i \text{)}
> \end{aligned}$$
>
> The split into the six single points ${\mathopen{}\left\{1\right\}\mathclose{}}, \ldots, {\mathopen{}\left\{6\right\}\mathclose{}}$ gives exactly $\sum_{x \in D} g(x)$, so the supremum is $\int_D g \, d\mu= \sum_{x \in D} g(x)$. For example, with $g(x) = x$,
>
> $$\begin{aligned}
> \int_D g \, d\mu&= 1 + 2 + \cdots + 6 \\
> &= 21.
> \end{aligned}$$
>
> *An infinite integral.* For the counting measure $\mu$ on $\mathbb{N}$ and the constant function $h(n) = 1$, the split with one set, $A_1 = \mathbb{N}$, gives the sum
>
> $$\begin{aligned}
> 1 \cdot \mu(\mathbb{N}) &= 1 \cdot \infty \\
> &= \infty,
> \end{aligned}$$
>
> so $\int_{\mathbb{N}} h \, d\mu= \infty$.

> **NOTE:**
>
> **Example 3 (A century of discoveries)** The [`discoveries`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/discoveries.html) data in R give the number of great inventions and scientific discoveries in each year from 1860 to 1959. Let $S$ be the [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of these 100 years, let $\mu$ be the [counting measure](measures-measure-spaces.llms.md#def-counting-measure) on $S$, and let $g(s)$ be the number of discoveries in year $s$.
>
> Each way to split $S$ gives one of the [sums](algebra-sums.llms.md#def-summation) in [Definition 2](#def-integral-nonneg):
>
> - *Split* $S$ into ten decades. Each decade has [measure](measures-measure-spaces.llms.md#def-measure) $10$. The smallest yearly counts in the decades are $0, 1, 0, 2, 0, 0, 2, 0, 1, 0$. The sum is $10$ times their total, which is $60$.
>
> - *Split* $S$ by the value of $g$. Let $A_k$ be the set of years with exactly $k$ discoveries. On $A_k$, the smallest value of $g$ is $k$. The sum over the values $k$ that occur is
>
>   $$\begin{aligned}
>   \sum_{k} k \cdot \mu(A_k)
>   &= 0 \cdot 9 + 1 \cdot 12 + \cdots + 12 \cdot 1 \\
>   &= 310.
>   \end{aligned}
>   \tag{1}$$
>
> The second split puts equal values together, so replacing each value by the smallest one in its set loses nothing. Its sum is the number of discoveries in all 100 years. As in [Example 2](#exm-integral-nonneg), no split of $S$ gives a larger sum than the total of the values, so this total is the [integral](#def-integral-nonneg):
>
> $$\int_S g \, d\mu= 310. \tag{2}$$
>
> [Figure 2](#fig-integral-nonneg-discoveries) compares the sum for the ten decades with the integral.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > yearly_counts <- as.numeric(datasets::discoveries)
> > yearly <- tibble::tibble(
> >   year = 1860:1959,
> >   discoveries = yearly_counts,
> >   decade = 10 * (year %/% 10)
> > ) |>
> >   dplyr::mutate(
> >     smallest = min(discoveries),
> >     .by = decade
> >   )
> > bar_colors <- c(
> >   "each year" = "lightblue",
> >   "decade minimum" = "#0072B2"
> > )
> > bar_order <- names(bar_colors)
> > # Whole numbers, because each value is a count
> > count_ticks <- seq(0, 12, by = 2)
> > year_label <- "Year"
> > count_label <- "Discoveries in the year"
> >
> > yearly |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = year) +
> >   ggplot2::geom_col(
> >     ggplot2::aes(
> >       y = discoveries,
> >       fill = "each year"
> >     ),
> >     width = 1
> >   ) +
> >   ggplot2::geom_col(
> >     ggplot2::aes(
> >       y = smallest,
> >       fill = "decade minimum"
> >     ),
> >     width = 1
> >   ) +
> >   ggplot2::scale_fill_manual(
> >     values = bar_colors,
> >     breaks = bar_order # check-unexplained-choices: allow
> >   ) +
> >   ggplot2::scale_y_continuous(
> >     breaks = count_ticks # check-unexplained-choices: allow
> >   ) +
> >   ggplot2::labs(
> >     x = year_label,
> >     y = count_label,
> >     fill = NULL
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
> > # R's discoveries data: one row per decade, from 1860
> > yearly_counts = np.array([
> >     [5, 3, 0, 2, 0, 3, 2, 3, 6, 1],
> >     [2, 1, 2, 1, 3, 3, 3, 5, 2, 4],
> >     [4, 0, 2, 3, 7, 12, 3, 10, 9, 2],
> >     [3, 7, 7, 2, 3, 3, 6, 2, 4, 3],
> >     [5, 2, 2, 4, 0, 4, 2, 5, 2, 3],
> >     [3, 6, 5, 8, 3, 6, 6, 0, 5, 2],
> >     [2, 2, 6, 3, 4, 4, 2, 2, 4, 7],
> >     [5, 3, 3, 0, 2, 2, 2, 1, 3, 4],
> >     [2, 2, 1, 1, 1, 2, 1, 4, 4, 3],
> >     [2, 1, 4, 1, 1, 1, 0, 0, 2, 0],
> > ])
> > decade_smallest = yearly_counts.min(axis=1)
> > bar_heights = yearly_counts.ravel()
> > box_heights = np.repeat(decade_smallest, 10)
> > years = np.arange(1860, 1960)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > light_bars = ax.bar(
> >     years,
> >     bar_heights,
> >     width=1,
> >     color="lightblue",
> >     label="each year",
> > )
> > dark_bars = ax.bar(
> >     years,
> >     box_heights,
> >     width=1,
> >     color="#0072B2",
> >     label="decade minimum",
> > )
> > x_title = ax.set_xlabel("Year")
> > y_title = ax.set_ylabel("Discoveries in the year")
> > key = fig.legend(loc="outside lower center", ncols=2)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![One light bar for each year from 1860 to 1959, as tall as the number of discoveries in that year. The tallest bar, in 1885, reaches 12. Dark boxes, one per decade, are as tall as the shortest bar of the decade. Six decades have a year with no discoveries, so they have no dark box. The other four boxes have heights 1, 2, 2 and 1.](measures-integrals_files/figure-html/integral-nonneg-discoveries-r-1.png)](measures-integrals_files/figure-html/integral-nonneg-discoveries-r-1.png "Figure 2: The number of discoveries in each year. The light bars have total area 310, which is the integral. The dark boxes have total area 60, which is the sum for the ten decades.")
> >
> > ## Python
> >
> > [![One light bar for each year from 1860 to 1959, as tall as the number of discoveries in that year. The tallest bar, in 1885, reaches 12. Dark boxes, one per decade, are as tall as the shortest bar of the decade. Six decades have a year with no discoveries, so they have no dark box. The other four boxes have heights 1, 2, 2 and 1.](measures-integrals_files/figure-html/integral-nonneg-discoveries-python-1.png)](measures-integrals_files/figure-html/integral-nonneg-discoveries-python-1.png "Figure 2: The number of discoveries in each year. The light bars have total area 310, which is the integral. The dark boxes have total area 60, which is the sum for the ten decades.")
> >
> > Figure 2: The number of discoveries in each year. The light bars have total area 310, which is the [integral](#def-integral-nonneg). The dark boxes have total area 60, which is the [sum](algebra-sums.llms.md#def-summation) for the ten decades.

# 3 Integrals of real-valued functions

> **NOTE:**
>
> *Remark 3* (A function in terms of its positive and negative parts). For a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : S \to \mathbb{R}$, with the [positive part](algebra-basics.llms.md#def-positive-negative-parts) and [negative part](algebra-basics.llms.md#def-negative-part), $f = f^{+} - f^{-}$ and $\mathopen{}\left|f\right|\mathclose{} = f^{+} + f^{-}$. ($f^{+}$, $f^{-}$, and $\mathopen{}\left|f\right|\mathclose{}$ are [measurable](#def-measurable-function) when $f$ is [\[3, Theorem 13.3\]](#ref-billingsley1995probability).)

> **NOTE:**
>
> **Definition 3 (Integral of a real-valued function)** Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space), and let $f : S \to \mathbb{R}$ be [measurable](#def-measurable-function). Let $f^{+}$ and $f^{-}$ be the [positive part](algebra-basics.llms.md#def-positive-negative-parts) and [negative part](algebra-basics.llms.md#def-negative-part) of $f$. The **integral** of $f$ with respect to $\mu$ is
>
> $$\int_S f \, d\mu\stackrel{\text{def}}{=}\int_S f^{+} \, d\mu- \int_S f^{-} \, d\mu,$$
>
> using [Definition 2](#def-integral-nonneg) for each term, when at least one of the two terms is finite; otherwise, the integral of $f$ is undefined.
>
> [\[3, Sec. 15\]](#ref-billingsley1995probability)

> **NOTE:**
>
> **Example 4 (An integral with positive and negative parts)** For the counting measure $\mu$ on the die rolls $D$, let $f(x) = x - 3$. Its values at $1, \ldots, 6$ are $-2, -1, 0, 1, 2, 3$, so:
>
> - $f^{+}$ has values $0, 0, 0, 1, 2, 3$, and $\int_D f^{+} \, d\mu= 6$ by [Example 2](#exm-integral-nonneg);
>
> - $f^{-}$ has values $2, 1, 0, 0, 0, 0$, and $\int_D f^{-} \, d\mu= 3$;
>
> - $$\begin{aligned}
>   \int_D f \, d\mu&= 6 - 3 \\
>   &= 3,
>   \end{aligned}$$
>
>   which is also
>
>   $$\begin{aligned}
>   \sum_{x \in D} (x - 3) &= 21 - 18 \\
>   &= 3.
>   \end{aligned}$$

> **NOTE:**
>
> Show code
>
> ``` downlit
> pnp_rolls_pf <- 1:6
> pnp_f_pf <- pnp_rolls_pf - 3
> pnp_plus_pf <- pmax(pnp_f_pf, 0)
> pnp_minus_pf <- pmax(-pnp_f_pf, 0)
> pnp_f_tbl_pf <- tibble::tibble(
>   x = pnp_rolls_pf, value = pnp_f_pf, panel = "f (sum = 3)"
> )
> pnp_plus_tbl_pf <- tibble::tibble(
>   x = pnp_rolls_pf, value = pnp_plus_pf, panel = "f+ (sum = 6)"
> )
> pnp_minus_tbl_pf <- tibble::tibble(
>   x = pnp_rolls_pf, value = pnp_minus_pf, panel = "f- (sum = 3)"
> )
> pnp_bars_pf <- dplyr::bind_rows(pnp_f_tbl_pf, pnp_plus_tbl_pf, pnp_minus_tbl_pf)
> pnp_aes_pf <- ggplot2::aes(x, value, fill = panel)
> pnp_colours_pf <- c("#0072B2", "#009E73", "#D55E00")
> ggplot2::ggplot(pnp_bars_pf, pnp_aes_pf) +
>   ggplot2::geom_col() +
>   ggplot2::facet_wrap(ggplot2::vars(panel)) +
>   ggplot2::scale_fill_manual(values = pnp_colours_pf) +
>   ggplot2::scale_x_continuous(breaks = pnp_rolls_pf) +
>   ggplot2::guides(fill = "none") +
>   ggplot2::labs(x = "Die roll x", y = "Value")
> ```
>
> Show code
>
> ``` python
> import matplotlib.pyplot as plt
> import numpy as np
>
> pnp_rolls_pf = np.arange(1, 7)
> pnp_f_pf = pnp_rolls_pf - 3
> pnp_panels_pf = [
>     ("f (sum = 3)", pnp_f_pf, "#0072B2"),
>     ("f+ (sum = 6)", np.maximum(pnp_f_pf, 0), "#009E73"),
>     ("f- (sum = 3)", np.maximum(-pnp_f_pf, 0), "#D55E00"),
> ]
> fig, axes = plt.subplots(1, 3, figsize=(7, 3.5), sharey=True,
>                          layout="constrained")
> for ax, (title, values, colour) in zip(axes, pnp_panels_pf):
>     ax.bar(pnp_rolls_pf, values, color=colour)
>     ax.set_title(title)
>     ax.set_xlabel("Die roll x")
> axes[0].set_ylabel("Value")
> plt.show()
> ```
>
> ## R
>
> [![Three bar charts side by side, each with the die rolls 1 to 6 on the horizontal axis. The left chart, f, has bars of height minus 2, minus 1, 0, 1, 2 and 3, the first two below the axis. The middle chart, the positive part, has bars of height 0, 0, 0, 1, 2 and 3, which sum to 6. The right chart, the negative part, has bars of height 2, 1, 0, 0, 0 and 0, which sum to 3.](measures-integrals_files/figure-html/positive-negative-parts-r-1.png)](measures-integrals_files/figure-html/positive-negative-parts-r-1.png "Figure 3: Let D be the die rolls of Example 4. The plot shows the function f(x) = x - 3 on D, its positive part, and its negative part. With the counting measure, each integral is the sum of the bar heights, and 6 - 3 = 3 is the integral of f.")
>
> ## Python
>
> [![Three bar charts side by side, each with the die rolls 1 to 6 on the horizontal axis. The left chart, f, has bars of height minus 2, minus 1, 0, 1, 2 and 3, the first two below the axis. The middle chart, the positive part, has bars of height 0, 0, 0, 1, 2 and 3, which sum to 6. The right chart, the negative part, has bars of height 2, 1, 0, 0, 0 and 0, which sum to 3.](measures-integrals_files/figure-html/positive-negative-parts-python-1.png)](measures-integrals_files/figure-html/positive-negative-parts-python-1.png "Figure 3: Let D be the die rolls of Example 4. The plot shows the function f(x) = x - 3 on D, its positive part, and its negative part. With the counting measure, each integral is the sum of the bar heights, and 6 - 3 = 3 is the integral of f.")
>
> Figure 3: Let $D$ be the die rolls of [Example 4](#exm-integral). The plot shows the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f(x) = x - 3$ on $D$, its [positive part](algebra-basics.llms.md#def-positive-negative-parts), and its [negative part](algebra-basics.llms.md#def-negative-part). With the [counting measure](measures-measure-spaces.llms.md#def-counting-measure), each [integral](#def-integral) is the [sum](algebra-sums.llms.md#def-summation) of the bar heights, and $6 - 3 = 3$ is the integral of $f$.

> **NOTE:**
>
> **Definition 4 (Absolutely integrable function, integrable function)** Let $(S, \mathcal{S}, \mu)$ be a [measure space](measures-measure-spaces.llms.md#def-measure-space). A [measurable](#def-measurable-function) function $f : S \to \mathbb{R}$ is **absolutely integrable** with respect to $\mu$ (often just called **integrable**) if the [integral](measures-integrals.llms.md#def-integral) of its [absolute value](algebra-basics.llms.md#def-absolute-value) is finite:
>
> $$\int_S \mathopen{}\left|f\right|\mathclose{} \, d\mu< \infty$$
>
> The property itself is called absolute integrability.

> **NOTE:**
>
> *Remark 4* (An absolutely integrable function has a finite integral). If $f$ is absolutely integrable, then $\int_S f^{+} \, d\mu$ and $\int_S f^{-} \, d\mu$ are both finite, because $f^{+} \le \mathopen{}\left|f\right|\mathclose{}$ and $f^{-} \le \mathopen{}\left|f\right|\mathclose{}$, so each sum in [Definition 2](#def-integral-nonneg) for $f^{+}$ or $f^{-}$ is at most the matching sum for $\mathopen{}\left|f\right|\mathclose{}$. So $\int_S f \, d\mu$ ([Definition 3](#def-integral)) is a real number.

> **NOTE:**
>
> **Example 5 (Absolutely integrable and not)**
>
> - For the counting measure on the die rolls $D$, $f(x) = x - 3$ ([Example 4](#exm-integral)) is absolutely integrable:
>
>   $$\begin{aligned}
>   \int_D \mathopen{}\left|f\right|\mathclose{} \, d\mu&= 2 + 1 + 0 + 1 + 2 + 3 \\
>   &= 9 \\
>   &< \infty
>   \end{aligned}$$
>
>   by [Example 2](#exm-integral-nonneg).
>
> - For the counting measure on $\mathbb{N}$, the constant function $h(n) = 1$ is not absolutely integrable, because
>
>   $$\begin{aligned}
>   \int_{\mathbb{N}} \mathopen{}\left|h\right|\mathclose{} \, d\mu&= \int_{\mathbb{N}} h \, d\mu\\
>   &= \infty
>   \end{aligned}$$
>
>   ([Example 2](#exm-integral-nonneg)).

# Definitions on this page

- [Definition 1 (Measurable function)](#def-measurable-function)
- [Definition 2 (Integral of a non-negative function)](#def-integral-nonneg)
- [Definition 3 (Integral of a real-valued function)](#def-integral)
- [Definition 4 (Absolutely integrable function, integrable function)](#def-absolutely-integrable)

Back to top

## References

\[1\]

Wikipedia contributors, “Measurable function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Measurable_function>

\[2\]

Wikipedia contributors, “Lebesgue integration — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Lebesgue_integration>

\[3\]

P. Billingsley, *Probability and measure*, 3rd ed. in Wiley series in probability and mathematical statistics. New York: Wiley, 1995.
