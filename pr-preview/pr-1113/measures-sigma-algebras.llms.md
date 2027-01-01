# Sigma-Algebras

Code

Published

Last modified: 2026-12-31 21:15:50 (PST)

# 1 Definition and properties

> **NOTE:**
>
> **Definition 1 (**$\sigma$-algebra ($\sigma$-field, Borel field)) A $\sigma$-algebra [\[1\]](#ref-wikipedia_sigma_algebra) (also called a $\sigma$-field [\[2\]](#ref-billingsley1995probability) or a **Borel field** [\[3\]](#ref-CaseBerg01), Definition 1.2.1) on a set $S$ is a [collection](https://morrison-lab.github.io/mcs/sets.html#def-collection) $\mathcal{S}$ of [subsets](https://morrison-lab.github.io/mcs/sets.html#def-subset) of $S$ that satisfies:
>
> - $\mathcal{S}$ contains $S$ itself.
> - For each set $A$ in $\mathcal{S}$, $\mathcal{S}$ contains its [complement](https://morrison-lab.github.io/mcs/sets.html#def-complement) $S \setminus A$.
> - For each [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) $A_1, A_2, \ldots$ of [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) in $\mathcal{S}$, $\mathcal{S}$ contains their union $\bigcup_{i=1}^{\infty} A_i$.

> **NOTE:**
>
> *Remark 1* (“Borel” in “Borel field”). The “Borel” in “Borel field” is a different use of “Borel” from the [Borel](#def-borel-sigma-algebra) $\sigma$-algebra on $\mathbb{R}$, which is one particular $\sigma$-algebra.

> **NOTE:**
>
> **Example 1 (**$\sigma$-algebras for die rolls) For the die rolls $D = {\mathopen{}\left\{1, 2, 3, 4, 5, 6\right\}\mathclose{}}$ ([sets of die rolls](https://morrison-lab.github.io/mcs/sets.html#exm-set)), the collection of all subsets of $D$ is a $\sigma$-algebra on $D$, since complements and unions of subsets of $D$ are again subsets of $D$. So is the smaller collection
>
> $${\mathopen{}\left\{\emptyset, {\mathopen{}\left\{2, 4, 6\right\}\mathclose{}}, {\mathopen{}\left\{1, 3, 5\right\}\mathclose{}}, D\right\}\mathclose{}}$$
>
> which contains $D$, the complement of each of its sets, and every union of its sets: for example, ${\mathopen{}\left\{2, 4, 6\right\}\mathclose{}} \cup {\mathopen{}\left\{1, 3, 5\right\}\mathclose{}} = D$.

> **NOTE:**
>
> **Example 2 (A collection that is not a** $\sigma$-algebra) The collection ${\mathopen{}\left\{\emptyset, {\mathopen{}\left\{1\right\}\mathclose{}}, D\right\}\mathclose{}}$ is not a $\sigma$-algebra on $D = {\mathopen{}\left\{1, 2, 3, 4, 5, 6\right\}\mathclose{}}$: it contains ${\mathopen{}\left\{1\right\}\mathclose{}}$ but not its complement $D \setminus {\mathopen{}\left\{1\right\}\mathclose{}} = {\mathopen{}\left\{2, 3, 4, 5, 6\right\}\mathclose{}}$.

> **NOTE:**
>
> **Example 3 (A** $\sigma$-algebra is closed under complements and countable unions) A $\sigma$-algebra $\mathcal{S}$ on a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) $S$ is [closed under](https://morrison-lab.github.io/mcs/functions.html#def-closed-under) [complements](https://morrison-lab.github.io/mcs/sets.html#def-complement) in $S$ and under [unions](https://morrison-lab.github.io/mcs/sets.html#def-union) of [sequences](https://morrison-lab.github.io/mcs/functions.html#def-sequence) of its [sets](https://morrison-lab.github.io/mcs/sets.html#def-set), because [Definition 1](#def-sigma-algebra) requires both. The [collection](https://morrison-lab.github.io/mcs/sets.html#def-collection) in [Example 2](#exm-not-sigma-algebra) is not closed under complements.

> **NOTE:**
>
> **Theorem 1 (Closure properties of a** $\sigma$-algebra) If $\mathcal{S}$ is a $\sigma$-algebra on a set $S$, then $\mathcal{S}$ contains:
>
> - the [empty set](https://morrison-lab.github.io/mcs/sets.html#def-empty-set) $\emptyset$;
> - the [union](https://morrison-lab.github.io/mcs/sets.html#def-union) $A_1 \cup \cdots \cup A_n$ of any [finitely many](https://morrison-lab.github.io/mcs/functions.html#def-finite-set) [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) $A_1, \ldots, A_n$ in $\mathcal{S}$;
> - the intersection $\bigcap_{i=1}^{\infty} A_i$ of any sequence $A_1, A_2, \ldots$ of sets in $\mathcal{S}$.

> **NOTE:**
>
> *Proof*. *Empty set.* $\mathcal{S}$ contains $S$, so it contains the complement of $S$, which is $S \setminus S = \emptyset$.
>
> *Finite unions.* Extend $A_1, \ldots, A_n$ to a sequence by setting
>
> $$\begin{aligned}
> A_{n+1} &= A_{n+2} \\
> &= \cdots \\
> &= \emptyset;
> \end{aligned}$$
>
> each of these sets is in $\mathcal{S}$, by the first part. Then:
>
> $$\begin{aligned}
> A_1 \cup \cdots \cup A_n
> &= A_1 \cup \cdots \cup A_n \cup \emptyset \cup \emptyset \cup \cdots
> && \text{(a union with } \emptyset \text{ adds no elements)} \\
> &= \bigcup_{i=1}^{\infty} A_i
> && \text{(} A_i = \emptyset \text{ for } i > n \text{)}
> \end{aligned}$$
>
> and $\mathcal{S}$ contains $\bigcup_{i=1}^{\infty} A_i$ by the union rule of [Definition 1](#def-sigma-algebra).
>
> *Countable intersections.* Each $A_i$ is a subset of $S$, so an element of $S$ is outside $S \setminus A_i$ exactly when it is in $A_i$; that is, $S \setminus (S \setminus A_i) = A_i$. So, by [De Morgan’s laws](https://morrison-lab.github.io/mcs/sets.html#thm-de-morgan):
>
> $$\begin{aligned}
> S \setminus \bigcup_{i=1}^{\infty} (S \setminus A_i)
> &= \bigcap_{i=1}^{\infty} \mathopen{}\left(S \setminus (S \setminus A_i)\right)\mathclose{}
> && \text{(De Morgan's laws)} \\
> &= \bigcap_{i=1}^{\infty} A_i
> && \text{(} S \setminus (S \setminus A_i) = A_i \text{)}
> \end{aligned}$$
>
> Each $S \setminus A_i$ is in $\mathcal{S}$ by the complement rule, so their union is in $\mathcal{S}$ by the union rule, and the complement of that union is in $\mathcal{S}$ by the complement rule again.
>
> So $\mathcal{S}$ is [closed under](https://morrison-lab.github.io/mcs/functions.html#def-closed-under) [finite](https://morrison-lab.github.io/mcs/functions.html#def-finite-set) [unions](https://morrison-lab.github.io/mcs/sets.html#def-union) and under intersections of sequences of its sets.

> **NOTE:**
>
> **Theorem 2 (All subsets form a** $\sigma$-algebra) For any set $S$, the collection of all subsets of $S$ is a $\sigma$-algebra on $S$.

> **NOTE:**
>
> *Proof*. Each condition of [Definition 1](#def-sigma-algebra) holds:
>
> - $S$ is a subset of itself.
> - For each subset $A$ of $S$, the complement $S \setminus A$ contains only elements of $S$, so it is a subset of $S$.
> - For each sequence $A_1, A_2, \ldots$ of subsets of $S$, every element of $\bigcup_{i=1}^{\infty} A_i$ is in some $A_i$ and so in $S$; the union is a subset of $S$.

> **NOTE:**
>
> **Theorem 3 (An intersection of** $\sigma$-algebras is a $\sigma$-algebra) Let $\mathcal{S}_j$ be a $\sigma$-algebra on a set $S$ for each $j$ in a nonempty set of indices $J$. Then their [intersection](https://morrison-lab.github.io/mcs/sets.html#def-intersection) $\bigcap_{j \in J} \mathcal{S}_j$, the collection of subsets of $S$ that are in every $\mathcal{S}_j$, is a $\sigma$-algebra on $S$.

> **NOTE:**
>
> *Proof*. Each condition of [Definition 1](#def-sigma-algebra) holds:
>
> - $S$ is in every $\mathcal{S}_j$, so it is in the intersection.
> - If $A$ is in the intersection, then $A$ is in every $\mathcal{S}_j$, so its complement $S \setminus A$ is in every $\mathcal{S}_j$, and so it is in the intersection.
> - If $A_1, A_2, \ldots$ are in the intersection, then they are in every $\mathcal{S}_j$, so their union $\bigcup_{i=1}^{\infty} A_i$ is in every $\mathcal{S}_j$, and so it is in the intersection.

# 2 Generated and Borel sigma-algebras

> **NOTE:**
>
> **Definition 2 (**$\sigma$-algebra generated by a collection) Let $\mathcal{C}$ be a [collection](https://morrison-lab.github.io/mcs/sets.html#def-collection) of [subsets](https://morrison-lab.github.io/mcs/sets.html#def-subset) of a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) $S$. The $\sigma$-algebra generated by $\mathcal{C}$, written ${\sigma\mathopen{}\left(\mathcal{C}\right)\mathclose{}}$, is the intersection of all the $\sigma$-algebras on $S$ that contain every set in $\mathcal{C}$.

> **NOTE:**
>
> *Remark 2* (The smallest $\sigma$-algebra containing $\mathcal{C}$). ${\sigma\mathopen{}\left(\mathcal{C}\right)\mathclose{}}$ is a $\sigma$-algebra by [Theorem 3](#thm-sigma-algebra-intersection) (the collection of all subsets of $S$ is one of the $\sigma$-algebras intersected, by [Theorem 2](#thm-power-set-sigma-algebra), so there is at least one). It contains every set in $\mathcal{C}$, and it is contained in every other $\sigma$-algebra on $S$ that does, so it is the smallest $\sigma$-algebra on $S$ that contains $\mathcal{C}$.

> **NOTE:**
>
> **Example 4 (The** $\sigma$-algebra generated by the even rolls) For the die rolls $D = {\mathopen{}\left\{1, 2, 3, 4, 5, 6\right\}\mathclose{}}$, let $\mathcal{C}= {\mathopen{}\left\{{\mathopen{}\left\{2, 4, 6\right\}\mathclose{}}\right\}\mathclose{}}$. Every $\sigma$-algebra on $D$ that contains ${\mathopen{}\left\{2, 4, 6\right\}\mathclose{}}$ must also contain $D$, the complement ${\mathopen{}\left\{1, 3, 5\right\}\mathclose{}}$, and $\emptyset$ ([Definition 1](#def-sigma-algebra) and [Theorem 1](#thm-sigma-algebra-closure)). The collection ${\mathopen{}\left\{\emptyset, {\mathopen{}\left\{2, 4, 6\right\}\mathclose{}}, {\mathopen{}\left\{1, 3, 5\right\}\mathclose{}}, D\right\}\mathclose{}}$ is already a $\sigma$-algebra ([Example 1](#exm-sigma-algebra)), so it is ${\sigma\mathopen{}\left(\mathcal{C}\right)\mathclose{}}$.

> **NOTE:**
>
> **Example 5 (The sets that a coarse record can count)** The [`Titanic`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/Titanic.html) data in R give the number of people aboard the ship in first class, in second class, in third class and in the crew. These four numbers are a first record, by group. Let $S$ be the [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of these four groups:
>
> $$S = {\mathopen{}\left\{\text{1st}, \text{2nd}, \text{3rd}, \text{crew}\right\}\mathclose{}}.
> \tag{1}$$
>
> Suppose that a second record says only whether each person was in the crew. It marks out one [subset](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-subset) of $S$, so let $\mathcal{C}= {\mathopen{}\left\{{\mathopen{}\left\{\text{crew}\right\}\mathclose{}}\right\}\mathclose{}}$. Every $\sigma$-algebra on $S$ that contains ${\mathopen{}\left\{\text{crew}\right\}\mathclose{}}$ also contains its [complement](https://morrison-lab.github.io/mcs/chapters/set-operations.html#def-complement), the set of the three passenger classes. It contains $S$ and $\emptyset$ too. These four sets already form a $\sigma$-algebra, so they are the $\sigma$-algebra generated by $\mathcal{C}$:
>
> $${\sigma\mathopen{}\left(\mathcal{C}\right)\mathclose{}}
> = {\mathopen{}\left\{\emptyset, {\mathopen{}\left\{\text{crew}\right\}\mathclose{}}, {\mathopen{}\left\{\text{1st}, \text{2nd}, \text{3rd}\right\}\mathclose{}}, S\right\}\mathclose{}}.
> \tag{2}$$
>
> The second record gives the number of people in the groups of each of these sets:
>
> - none in $\emptyset$;
> - 885 in ${\mathopen{}\left\{\text{crew}\right\}\mathclose{}}$;
> - 1,316 in ${\mathopen{}\left\{\text{1st}, \text{2nd}, \text{3rd}\right\}\mathclose{}}$;
> - 2,201 in $S$.
>
> The set ${\mathopen{}\left\{\text{1st}\right\}\mathclose{}}$ is not in ${\sigma\mathopen{}\left(\mathcal{C}\right)\mathclose{}}$, and the second record cannot give its number. [Figure 1](#fig-generated-sigma-algebra-titanic) compares the first record with the second.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > full_label <- "Full record"
> > coarse_label <- "Crew or passenger"
> > people_label <- "People aboard"
> > full_blocks <- datasets::Titanic |>
> >   as.data.frame() |>
> >   dplyr::summarize(
> >     people = sum(Freq),
> >     .by = Class
> >   ) |>
> >   dplyr::mutate(
> >     group = as.character(Class),
> >     record = full_label
> >   )
> > coarse_blocks <- full_blocks |>
> >   dplyr::mutate(
> >     group = ifelse(group == "Crew", "Crew", "Passengers"),
> >     record = coarse_label
> >   ) |>
> >   dplyr::summarize(
> >     people = sum(people),
> >     .by = c(record, group)
> >   )
> > record_blocks <- full_blocks |>
> >   dplyr::bind_rows(coarse_blocks) |>
> >   dplyr::mutate(
> >     right = cumsum(people),
> >     middle = right - people / 2,
> >     .by = record
> >   )
> > group_colors <- c(
> >   "1st" = "#deebf7",
> >   "2nd" = "#c6dbef",
> >   "3rd" = "#9ecae1",
> >   Passengers = "#c6dbef",
> >   Crew = "#fdbf6f"
> > )
> >
> > record_blocks |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = middle,
> >     y = record
> >   ) +
> >   ggplot2::geom_tile(
> >     ggplot2::aes(
> >       width = people,
> >       fill = group
> >     ),
> >     height = 0.7,
> >     color = "black"
> >   ) +
> >   ggplot2::geom_text(
> >     ggplot2::aes(label = group),
> >     size = 3.5
> >   ) +
> >   ggplot2::scale_fill_manual(values = group_colors) +
> >   ggplot2::labs(
> >     x = people_label,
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
> > # R's Titanic data, summed over sex, age and survival
> > full_record = {"1st": 325, "2nd": 285, "3rd": 706, "Crew": 885}
> > n_crew = full_record["Crew"]
> > people_counts = full_record.values()
> > n_aboard = sum(people_counts)
> > n_passengers = n_aboard - n_crew
> > coarse_record = {"Passengers": n_passengers, "Crew": n_crew}
> > group_colors = {
> >     "1st": "#deebf7",
> >     "2nd": "#c6dbef",
> >     "3rd": "#9ecae1",
> >     "Passengers": "#c6dbef",
> >     "Crew": "#fdbf6f",
> > }
> > records = {
> >     "Crew or passenger": coarse_record,
> >     "Full record": full_record,
> > }
> >
> > fig, ax = plt.subplots(figsize=(7, 2.5), layout="constrained")
> > for name, groups in records.items():
> >     left = 0
> >     for group, people in groups.items():
> >         block = ax.barh(
> >             name,
> >             people,
> >             left=left,
> >             height=0.7,
> >             color=group_colors[group],
> >             edgecolor="black",
> >         )
> >         label = ax.text(
> >             left + people / 2,
> >             name,
> >             group,
> >             ha="center",
> >             va="center",
> >         )
> >         left += people
> > x_title = ax.set_xlabel("People aboard")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Two horizontal bars of the same length, about 2,200 people. The bar for the full record is cut into four blocks: 1st, 2nd and 3rd class, and crew. The bar for the second record is cut only once, at the start of the crew block, so the three classes are one block of passengers.](measures-sigma-algebras_files/figure-html/generated-sigma-algebra-titanic-r-1.png)](measures-sigma-algebras_files/figure-html/generated-sigma-algebra-titanic-r-1.png "Figure 1: The people aboard the Titanic in two records. The full record can count any set of the four groups. The second record can count only the sets in the \sigma-algebra generated by the set {\mathopen{}\left\{\text{crew}\right\}\mathclose{}}.")
> >
> > ## Python
> >
> > [![Two horizontal bars of the same length, about 2,200 people. The bar for the full record is cut into four blocks: 1st, 2nd and 3rd class, and crew. The bar for the second record is cut only once, at the start of the crew block, so the three classes are one block of passengers.](measures-sigma-algebras_files/figure-html/generated-sigma-algebra-titanic-python-1.png)](measures-sigma-algebras_files/figure-html/generated-sigma-algebra-titanic-python-1.png "Figure 1: The people aboard the Titanic in two records. The full record can count any set of the four groups. The second record can count only the sets in the \sigma-algebra generated by the set {\mathopen{}\left\{\text{crew}\right\}\mathclose{}}.")
> >
> > Figure 1: The people aboard the Titanic in two records. The full record can count any [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of the four groups. The second record can count only the sets in the $\sigma$-algebra generated by the set ${\mathopen{}\left\{\text{crew}\right\}\mathclose{}}$.

> **NOTE:**
>
> **Definition 3 (Borel** $\sigma$-algebra) The **Borel** $\sigma$-algebra on $\mathbb{R}$, written $\mathcal{B}$, is the $\sigma$-algebra generated by ([Definition 2](#def-generated-sigma-algebra)) the [collection](https://morrison-lab.github.io/mcs/sets.html#def-collection) of all [intervals](https://morrison-lab.github.io/mcs/sets.html#def-interval).

> **NOTE:**
>
> **Example 6 (The Borel** $\sigma$-algebra contains $\mathbb{R}$ and the half-lines) The [interval](https://morrison-lab.github.io/mcs/sets.html#def-interval) $(-\infty, 0)$ is in $\mathcal{B}$ by [Definition 3](#def-borel-sigma-algebra). So is its [complement](https://morrison-lab.github.io/mcs/sets.html#def-complement) $[0, \infty)$, because $\mathcal{B}$ is a $\sigma$-algebra ([Definition 1](#def-sigma-algebra)). The [set](https://morrison-lab.github.io/mcs/sets.html#def-set) $\mathbb{R}$ is in $\mathcal{B}$ too: a $\sigma$-algebra on $\mathbb{R}$ contains $\mathbb{R}$ itself.

> **NOTE:**
>
> **Definition 4 (Borel set)** A **Borel set** [\[4\]](#ref-wikipedia_borel_set) is a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) in the [Borel](#def-borel-sigma-algebra) $\sigma$-algebra $\mathcal{B}$.

> **NOTE:**
>
> **Example 7 (Some Borel sets)**
>
> - Every [interval](https://morrison-lab.github.io/mcs/sets.html#def-interval), such as $[0, 1]$, $(2, 5)$, or $[0, \infty)$, is a [Borel set](#def-borel-set).
> - A single point ${\mathopen{}\left\{a\right\}\mathclose{}} = [a, a]$ is an interval, so it is a Borel set.
> - The [integers](https://morrison-lab.github.io/mcs/number-systems.html#def-integers) are a Borel set: they are the [union](https://morrison-lab.github.io/mcs/sets.html#def-union) of the [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) of single points ${\mathopen{}\left\{0\right\}\mathclose{}}, {\mathopen{}\left\{1\right\}\mathclose{}}, {\mathopen{}\left\{-1\right\}\mathclose{}}, {\mathopen{}\left\{2\right\}\mathclose{}}, {\mathopen{}\left\{-2\right\}\mathclose{}}, \ldots$ ([countable and uncountable sets](https://morrison-lab.github.io/mcs/functions.html#exm-countable-set) lists them this way), and $\mathcal{B}$ contains that union by [Definition 1](#def-sigma-algebra).
> - The [complement](https://morrison-lab.github.io/mcs/sets.html#def-complement) $\mathbb{R}\setminus [0, 1]$ is a Borel set, because $\mathcal{B}$ contains the complement of each of its sets.

# Definitions on this page

- [Definition 1 (](#def-sigma-algebra)$\sigma$-algebra ($\sigma$-field, Borel field))
- [Definition 2 (](#def-generated-sigma-algebra)$\sigma$-algebra generated by a collection)
- [Definition 3 (Borel](#def-borel-sigma-algebra) $\sigma$-algebra)
- [Definition 4 (Borel set)](#def-borel-set)

Back to top

## References

\[1\]

Wikipedia contributors, “Sigma-algebra — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/%CF%83-algebra>

\[2\]

P. Billingsley, *Probability and measure*, 3rd ed. in Wiley series in probability and mathematical statistics. New York: Wiley, 1995.

\[3\]

G. Casella and R. Berger, *Statistical inference*, 2nd ed. Cengage Learning, 2002. Available: <https://www.cengage.com/c/statistical-inference-2e-casella-berger/9780534243128/>

\[4\]

Wikipedia contributors, “Borel set — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Borel_set>
