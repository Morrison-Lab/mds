# Additivity

Code

Published

Last modified: 2027-01-01 19:04:41 (PST)

# 1 Finite additivity

> **NOTE:**
>
> **Definition 1 (Finite additivity)** Let $\mathcal{S}$ be a $\sigma$-algebra on a set $S$. A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $\mu: \mathcal{S}\to [0, \infty]$, with values in the [extended non-negative reals](https://morrison-lab.github.io/mcs/sets.html#def-extended-nonneg-reals), is **finitely additive** [\[1\]](#ref-wikipedia_sigma_additive_set_function) if, for every finite collection of [pairwise disjoint](https://morrison-lab.github.io/mcs/sets.html#def-pairwise-disjoint) [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) $A_1, \ldots, A_n$ in $\mathcal{S}$, the value of their union is the sum of their values:
>
> $$\mu(A_1 \cup \cdots \cup A_n) = \sum_{i=1}^n\mu(A_i)$$

> **NOTE:**
>
> **Example 1 (Counting elements is finitely additive)** For the die rolls $D = {\mathopen{}\left\{1, 2, 3, 4, 5, 6\right\}\mathclose{}}$ ([sets of die rolls](https://morrison-lab.github.io/mcs/sets.html#exm-set)), let $\mu(A) \stackrel{\text{def}}{=}\mathopen{}\left|A\right|\mathclose{}$, the number of elements of $A$ ([cardinality](https://morrison-lab.github.io/mcs/functions.html#def-cardinality)), for each set $A$ in the $\sigma$-algebra of all subsets of $D$ ([Example 1 in Sigma-Algebras](measures-sigma-algebras.llms.md#exm-sigma-algebra)). The sets ${\mathopen{}\left\{1, 2\right\}\mathclose{}}$ and ${\mathopen{}\left\{5, 6\right\}\mathclose{}}$ are pairwise disjoint ([low, middle and high die rolls](https://morrison-lab.github.io/mcs/sets.html#exm-pairwise-disjoint)), and:
>
> $$\begin{aligned}
> \mu({\mathopen{}\left\{1, 2\right\}\mathclose{}} \cup {\mathopen{}\left\{5, 6\right\}\mathclose{}})
> &= \mu({\mathopen{}\left\{1, 2, 5, 6\right\}\mathclose{}})
> && \text{(take the union)} \\
> &= 4
> && \text{(count the elements)} \\
> &= 2 + 2
> && \text{(write 4 as a sum)} \\
> &= \mu({\mathopen{}\left\{1, 2\right\}\mathclose{}}) + \mu({\mathopen{}\left\{5, 6\right\}\mathclose{}})
> && \text{(count each set's elements)}
> \end{aligned}$$
>
> The same holds for any pairwise disjoint sets, because the sizes of disjoint sets add, so $\mu$ is finitely additive.

> **NOTE:**
>
> **Example 2 (Squaring the count is not finitely additive)** On the same $\sigma$-algebra, let $\nu(A) \stackrel{\text{def}}{=}\mathopen{}\left|A\right|\mathclose{}^2$. The sets ${\mathopen{}\left\{1\right\}\mathclose{}}$ and ${\mathopen{}\left\{2\right\}\mathclose{}}$ are pairwise disjoint, but
>
> $$\begin{aligned}
> \nu({\mathopen{}\left\{1\right\}\mathclose{}} \cup {\mathopen{}\left\{2\right\}\mathclose{}})
> &= \nu({\mathopen{}\left\{1, 2\right\}\mathclose{}})
> && \text{(take the union)} \\
> &= 2^2 \\
> &= 4,
> && \text{(count, then square)} \\
> \nu({\mathopen{}\left\{1\right\}\mathclose{}}) + \nu({\mathopen{}\left\{2\right\}\mathclose{}})
> &= 1^2 + 1^2 \\
> &= 2,
> && \text{(count each set, then square)}
> \end{aligned}$$
>
> and $4 \ne 2$, so $\nu$ is not finitely additive.

> **NOTE:**
>
> **Example 3 (Land area is finitely additive)** The [`islands`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/islands.html) data in R give the area of each of the world’s 48 landmasses larger than 10,000 square miles. Let $S$ be the [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of these landmasses, with the $\sigma$-algebra of all its [subsets](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-subset). For each $A \subseteq S$, let $\mu(A)$ be the total area of the landmasses in $A$, in thousands of square miles.
>
> The sets ${\mathopen{}\left\{\text{Asia}, \text{Europe}\right\}\mathclose{}}$ and ${\mathopen{}\left\{\text{Africa}\right\}\mathclose{}}$ are [disjoint](https://morrison-lab.github.io/mcs/chapters/set-operations.html#def-pairwise-disjoint), and:
>
> $$\begin{aligned}
> &\mu({\mathopen{}\left\{\text{Asia}, \text{Europe}\right\}\mathclose{}} \cup {\mathopen{}\left\{\text{Africa}\right\}\mathclose{}}) \\
> &\quad= \mu({\mathopen{}\left\{\text{Asia}, \text{Europe}, \text{Africa}\right\}\mathclose{}})
> && \text{(take the union)} \\
> &\quad= 16{,}988 + 3{,}745 + 11{,}506
> && \text{(add the areas)} \\
> &\quad= 20{,}733 + 11{,}506
> && \text{(add the first two)} \\
> &\quad= \mu({\mathopen{}\left\{\text{Asia}, \text{Europe}\right\}\mathclose{}}) + \mu({\mathopen{}\left\{\text{Africa}\right\}\mathclose{}}).
> && \text{(total area of each set)}
> \end{aligned}
> \tag{1}$$
>
> The same holds for any pairwise disjoint sets, because each landmass is in at most one of them, so its area is added once. So $\mu$ is [finitely additive](#def-finite-additivity).
>
> The definition states this equation only for disjoint sets. The sets ${\mathopen{}\left\{\text{Asia}, \text{Europe}\right\}\mathclose{}}$ and ${\mathopen{}\left\{\text{Europe}, \text{Africa}\right\}\mathclose{}}$ share Europe. Their values add up to 35,984, but their [union](https://morrison-lab.github.io/mcs/chapters/set-operations.html#def-union) has the value 32,239. The difference is 3,745, the area of Europe, which the [sum](algebra-sums.llms.md#def-summation) counts twice. [Figure 1](#fig-finite-additivity-islands) shows both cases.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > island_areas <- datasets::islands
> > disjoint_label <- "Asia and Europe, with Africa"
> > overlap_label <- "Asia and Europe, with Europe and Africa"
> > union_label <- "Value of the union"
> > sum_label <- "Sum of the two values"
> > blocks <- tibble::tribble(
> >   ~sets, ~bar, ~landmass, ~place,
> >   disjoint_label, union_label, "Asia", 1,
> >   disjoint_label, union_label, "Europe", 2,
> >   disjoint_label, union_label, "Africa", 3,
> >   disjoint_label, sum_label, "Asia", 1,
> >   disjoint_label, sum_label, "Europe", 2,
> >   disjoint_label, sum_label, "Africa", 3,
> >   overlap_label, union_label, "Asia", 1,
> >   overlap_label, union_label, "Europe", 2,
> >   overlap_label, union_label, "Africa", 3,
> >   overlap_label, sum_label, "Asia", 1,
> >   overlap_label, sum_label, "Europe", 2,
> >   overlap_label, sum_label, "Europe", 3,
> >   overlap_label, sum_label, "Africa", 4
> > ) |>
> >   dplyr::mutate(area = island_areas[landmass]) |>
> >   dplyr::mutate(
> >     right = cumsum(area),
> >     middle = right - area / 2,
> >     .by = c(sets, bar)
> >   )
> > land_colors <- c(
> >   Asia = "#a6cee3",
> >   Europe = "#fdbf6f",
> >   Africa = "#b2df8a"
> > )
> > area_label <- "Area (thousands of square miles)"
> >
> > blocks |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = middle,
> >     y = bar
> >   ) +
> >   ggplot2::geom_tile(
> >     ggplot2::aes(
> >       width = area,
> >       fill = landmass
> >     ),
> >     height = 0.7,
> >     color = "white"
> >   ) +
> >   ggplot2::geom_text(
> >     ggplot2::aes(label = landmass),
> >     size = 3
> >   ) +
> >   ggplot2::facet_wrap(
> >     "sets",
> >     ncol = 1
> >   ) +
> >   ggplot2::scale_fill_manual(values = land_colors) +
> >   ggplot2::labs(
> >     x = area_label,
> >     y = NULL
> >   ) +
> >   ggplot2::theme(legend.position = "none")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > # From R's islands data, in thousands of square miles
> > areas = {"Asia": 16988, "Europe": 3745, "Africa": 11506}
> > land_colors = {
> >     "Asia": "#a6cee3",
> >     "Europe": "#fdbf6f",
> >     "Africa": "#b2df8a",
> > }
> > union_blocks = ["Asia", "Europe", "Africa"]
> > overlap_blocks = ["Asia", "Europe", "Europe", "Africa"]
> > panels = {
> >     "Asia and Europe, with Africa": union_blocks,
> >     "Asia and Europe, with Europe and Africa": overlap_blocks,
> > }
> >
> > fig, axes = plt.subplots(
> >     nrows=2, figsize=(7, 4), sharex=True, layout="constrained"
> > )
> > for ax, sets in zip(axes, panels, strict=True):
> >     bars = {
> >         "Sum of the two values": panels[sets],
> >         "Value of the union": union_blocks,
> >     }
> >     for name, blocks in bars.items():
> >         left = 0
> >         for landmass in blocks:
> >             area = areas[landmass]
> >             block = ax.barh(
> >                 name,
> >                 area,
> >                 left=left,
> >                 height=0.7,
> >                 color=land_colors[landmass],
> >                 edgecolor="white",
> >             )
> >             label = ax.text(
> >                 left + area / 2,
> >                 name,
> >                 landmass,
> >                 ha="center",
> >                 va="center",
> >                 fontsize=9,
> >             )
> >             left += area
> >     panel_title = ax.set_title(sets, fontsize=10)
> > x_title = axes[1].set_xlabel("Area (thousands of square miles)")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two panels, each with two stacked horizontal bars. In the top panel, for the disjoint sets, both bars are made of Asia, Europe and Africa and have the same length, about 32,000. In the bottom panel, for the overlapping sets, the bar for the union is the same as before. The bar for the sum has a second Europe block, so it is longer, about 36,000.](measures-additivity_files/figure-html/finite-additivity-islands-r-1.png)](measures-additivity_files/figure-html/finite-additivity-islands-r-1.png "Figure 1: The value of the union of two sets of landmasses, and the sum of their values. The two are equal for the disjoint sets in the top panel. In the bottom panel both sets contain Europe, so the sum counts it twice.")
> >
> > ## Python
> >
> > [![Two panels, each with two stacked horizontal bars. In the top panel, for the disjoint sets, both bars are made of Asia, Europe and Africa and have the same length, about 32,000. In the bottom panel, for the overlapping sets, the bar for the union is the same as before. The bar for the sum has a second Europe block, so it is longer, about 36,000.](measures-additivity_files/figure-html/finite-additivity-islands-python-1.png)](measures-additivity_files/figure-html/finite-additivity-islands-python-1.png "Figure 1: The value of the union of two sets of landmasses, and the sum of their values. The two are equal for the disjoint sets in the top panel. In the bottom panel both sets contain Europe, so the sum counts it twice.")
> >
> > Figure 1: The value of the [union](https://morrison-lab.github.io/mcs/chapters/set-operations.html#def-union) of two [sets](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of landmasses, and the [sum](algebra-sums.llms.md#def-summation) of their values. The two are equal for the [disjoint](https://morrison-lab.github.io/mcs/chapters/set-operations.html#def-pairwise-disjoint) sets in the top panel. In the bottom panel both sets contain Europe, so the sum counts it twice.

# 2 Countable additivity

> **NOTE:**
>
> **Definition 2 (Countable additivity (**$\sigma$-additivity)) Let $\mathcal{S}$ be a $\sigma$-algebra on a set $S$. A function $\mu: \mathcal{S}\to [0, \infty]$ is **countably additive** [\[1\]](#ref-wikipedia_sigma_additive_set_function) (also called $\sigma$-additive) if, for every sequence of [pairwise disjoint](https://morrison-lab.github.io/mcs/sets.html#def-pairwise-disjoint) [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) $A_1, A_2, \ldots$ in $\mathcal{S}$, the value of their union is the sum of their values:
>
> $$\mu\mathopen{}\left(\bigcup_{i=1}^{\infty} A_i\right)\mathclose{} = \sum_{i=1}^{\infty} \mu(A_i)$$

> **NOTE:**
>
> **Example 4 (Counting elements is countably additive)** For the counting function $\mu(A) \stackrel{\text{def}}{=}\mathopen{}\left|A\right|\mathclose{}$ of [Example 1](#exm-finite-additivity), take any sequence of pairwise disjoint sets $A_1, A_2, \ldots$. No two of them share an element, and $D$ has only six elements, so at most six of the $A_i$ contain any elements; the rest are $\emptyset$, with $\mu(\emptyset) = 0$. The infinite sum therefore has at most six nonzero terms, and finite additivity ([Example 1](#exm-finite-additivity)) shows that those terms add up to $\mu$ of the union. So $\mu$ is countably additive.

> **NOTE:**
>
> *Remark 1* (The sum in countable additivity always has a value). By [sums of non-negative terms](algebra-polynomials.llms.md#lem-nonneg-series), the right-hand side of the equation in [Definition 2](#def-countable-additivity), $\sum_{i=1}^{\infty} \mu(A_i)$, always has a value, because each $\mu(A_i)$ is in $[0, \infty]$. For example, if $\mu(A_i) = 1/2^i$ for each $i$, the partial sums are $s_n = 1 - 1/2^n$, and the sum is $1$; if $\mu(A_i) = 1$ for each $i$, the partial sums are $s_n = n$, and the sum is $\infty$.

> **NOTE:**
>
> **Lemma 1 (Countable additivity and the empty set)** If $\mu$ is a [countably additive](#def-countable-additivity) function on a $\sigma$-algebra $\mathcal{S}$, then $\mu(\emptyset) = 0$ or $\mu(\emptyset) = \infty$.

> **NOTE:**
>
> *Proof*. The set $\emptyset = S \setminus S$ is in $\mathcal{S}$, as the complement of $S$, and the sequence $\emptyset, \emptyset, \ldots$ is pairwise disjoint with union $\emptyset$, so:
>
> $$\begin{aligned}
> \mu(\emptyset)
> &= \mu\mathopen{}\left(\bigcup_{i=1}^{\infty} \emptyset\right)\mathclose{}
> && \text{(the union of copies of } \emptyset \text{ is } \emptyset \text{)} \\
> &= \sum_{i=1}^{\infty} \mu(\emptyset)
> && \text{(countable additivity)}
> \end{aligned}$$
>
> If $\mu(\emptyset) = c$ for a finite $c > 0$, the right-hand side is $c + c + \cdots = \infty \neq c$, a [contradiction](https://morrison-lab.github.io/mcs/proof-writing.html#def-proof-by-contradiction). So $\mu(\emptyset)$ is 0 or $\infty$.

> **NOTE:**
>
> **Example 5 (A countably additive function with** $\mu(\emptyset) = 0$) The counting function $\mu(A) \stackrel{\text{def}}{=}\mathopen{}\left|A\right|\mathclose{}$ of [Example 4](#exm-countable-additivity) is countably additive, and:
>
> $$\begin{aligned}
> \mu(\emptyset)
> &= \mathopen{}\left|\emptyset\right|\mathclose{}
> && \text{(definition of } \mu\text{)} \\
> &= 0
> && \text{(} \emptyset \text{ has no elements)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 6 (A countably additive function with** $\mu(\emptyset) = \infty$) For the die rolls $D = {\mathopen{}\left\{1, 2, 3, 4, 5, 6\right\}\mathclose{}}$ ([sets of die rolls](https://morrison-lab.github.io/mcs/sets.html#exm-set)), let $\mu(A) \stackrel{\text{def}}{=}\infty$ for every set $A$ in the $\sigma$-algebra of all subsets of $D$ ([Example 1 in Sigma-Algebras](measures-sigma-algebras.llms.md#exm-sigma-algebra)), including $A = \emptyset$. For any sequence of pairwise disjoint sets $A_1, A_2, \ldots$, the left-hand side of the countable additivity equation is:
>
> $$\begin{aligned}
> \mu\mathopen{}\left(\bigcup_{i=1}^{\infty} A_i\right)\mathclose{}
> &= \infty
> && \text{(definition of } \mu\text{)}
> \end{aligned}$$
>
> and the right-hand side, the [limit](algebra-polynomials.llms.md#def-sequence-limit) of its [partial sums](algebra-polynomials.llms.md#def-partial-sum) ([sums of non-negative terms](algebra-polynomials.llms.md#lem-nonneg-series)), is:
>
> $$\begin{aligned}
> \sum_{i=1}^{\infty} \mu(A_i)
> &= \infty + \infty + \cdots
> && \text{(definition of } \mu\text{)} \\
> &= \infty
> && \text{(every partial sum is } \infty \text{)}
> \end{aligned}$$
>
> The two sides agree, so $\mu$ is countably additive, and $\mu(\emptyset) = \infty$.

> **NOTE:**
>
> *Remark 2* ($\mu(\emptyset) = 0$ is an extra requirement). [Example 5](#exm-empty-set-zero) and [Example 6](#exm-empty-set-infinity) show that both values allowed by [Lemma 1](#lem-countable-additivity-empty) occur for countably additive functions. So $\mu(\emptyset) = 0$ is an extra requirement, not a consequence of countable additivity.

> **NOTE:**
>
> **Theorem 1 (Countable additivity implies finite additivity)** If $\mu$ is a [countably additive](#def-countable-additivity) function on a $\sigma$-algebra $\mathcal{S}$, and $\mu(\emptyset) = 0$, then $\mu$ is [finitely additive](#def-finite-additivity).

> **NOTE:**
>
> *Proof*. Let $A_1, \ldots, A_n$ be pairwise disjoint sets in $\mathcal{S}$, and extend them to a sequence by setting
>
> $$\begin{aligned}
> A_{n+1} &= A_{n+2} \\
> &= \cdots \\
> &= \emptyset.
> \end{aligned}$$
>
> The extended sequence is still pairwise disjoint, since $\emptyset$ shares no element with any set, and its union is $A_1 \cup \cdots \cup A_n$. So:
>
> $$\begin{aligned}
> \mu(A_1 \cup \cdots \cup A_n)
> &= \mu\mathopen{}\left(\bigcup_{i=1}^{\infty} A_i\right)\mathclose{}
> && \text{(} A_i = \emptyset \text{ for } i > n \text{)} \\
> &= \sum_{i=1}^{\infty} \mu(A_i)
> && \text{(countable additivity)} \\
> &= \sum_{i=1}^n\mu(A_i) + \sum_{i=n+1}^{\infty} \mu(\emptyset)
> && \text{(} A_i = \emptyset \text{ for } i > n \text{)} \\
> &= \sum_{i=1}^n\mu(A_i)
> && \text{(} \mu(\emptyset) = 0 \text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 7 (Finitely additive but not countably additive)** Let $S = {\mathopen{}\left\{0, 1, 2, \ldots\right\}\mathclose{}}$, with the $\sigma$-algebra of all subsets of $S$ ([Theorem 2 in Sigma-Algebras](measures-sigma-algebras.llms.md#thm-power-set-sigma-algebra)), and define:
>
> $$\mu(A) \stackrel{\text{def}}{=}\begin{cases}
> 0 & \text{if } A \text{ is finite} \\
> \infty & \text{if } A \text{ is infinite}
> \end{cases}$$
>
> $\mu$ is finitely additive. Let $A_1, \ldots, A_n$ be pairwise disjoint subsets of $S$. If every $A_i$ is finite, then so is their union, and:
>
> $$\begin{aligned}
> \mu(A_1 \cup \cdots \cup A_n)
> &= 0
> && \text{(a finite union of finite sets is finite)} \\
> &= \sum_{i=1}^n0
> && \text{(a sum of zeros is 0)} \\
> &= \sum_{i=1}^n\mu(A_i)
> && \text{(each } A_i \text{ is finite)}
> \end{aligned}$$
>
> If some $A_k$ is infinite, then the union, which contains $A_k$, is infinite too, and:
>
> $$\begin{aligned}
> \mu(A_1 \cup \cdots \cup A_n)
> &= \infty
> && \text{(the union is infinite)} \\
> &= \mu(A_k) + \sum_{i \in \mathopen{}\left\{1, \ldots, n\right\}\mathclose{} \setminus \mathopen{}\left\{k\right\}\mathclose{}} \mu(A_i)
> && \text{(} \mu(A_k) = \infty \text{, and } \infty + x = \infty \text{)} \\
> &= \sum_{i=1}^n\mu(A_i)
> && \text{(regroup the terms)}
> \end{aligned}$$
>
> $\mu$ is not countably additive. The single-element sets ${\mathopen{}\left\{0\right\}\mathclose{}}, {\mathopen{}\left\{1\right\}\mathclose{}}, {\mathopen{}\left\{2\right\}\mathclose{}}, \ldots$ are pairwise disjoint, and their union is $S$, which is infinite. So:
>
> $$\begin{aligned}
> \mu\mathopen{}\left(\bigcup_{k=0}^{\infty} {\mathopen{}\left\{k\right\}\mathclose{}}\right)\mathclose{}
> &= \mu(S)
> && \text{(the union is } S \text{)} \\
> &= \infty
> && \text{(} S \text{ is infinite)}
> \end{aligned}$$
>
> but:
>
> $$\begin{aligned}
> \sum_{k=0}^{\infty} \mu({\mathopen{}\left\{k\right\}\mathclose{}})
> &= 0 + 0 + \cdots
> && \text{(each } {\mathopen{}\left\{k\right\}\mathclose{}} \text{ is finite)} \\
> &= 0
> && \text{(every partial sum is 0)}
> \end{aligned}$$

> **NOTE:**
>
> *Remark 3* (Finite additivity does not imply countable additivity). [Example 7](#exm-finite-not-countable) shows that the [converse](https://morrison-lab.github.io/mcs/proof-writing.html#def-converse) of [Theorem 1](#thm-countable-implies-finite) fails, even when $\mu(\emptyset) = 0$: a finitely additive function need not be countably additive [\[1\]](#ref-wikipedia_sigma_additive_set_function). The function $\mu$ in [Example 7](#exm-finite-not-countable) has $\mu(\emptyset) = 0$, because $\emptyset$ is finite.

# Definitions on this page

- [Definition 1 (Finite additivity)](#def-finite-additivity)
- [Definition 2 (Countable additivity (](#def-countable-additivity)$\sigma$-additivity))

Back to top

## References

\[1\]

Wikipedia contributors, “Sigma-additive set function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Sigma-additive_set_function>
