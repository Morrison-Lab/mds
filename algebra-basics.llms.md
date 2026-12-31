# Equalities, Inequalities and Minimizers

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-31 15:02:42 (PST)

# 1 Equalities

Mastery of [Elementary Algebra](https://en.wikipedia.org/wiki/Elementary_algebra) (a.k.a. “College Algebra”) is a prerequisite for calculus, which is in turn a prerequisite for most statistics and data science courses. Nevertheless, each year, some students are still uncomfortable with algebraic manipulations of mathematical formulas. Therefore, I include this section as a quick reference.

> **NOTE:**
>
> **Theorem 1 (Equalities are transitive)** If $a=b$ and $b=c$, then $a=c$. That is, $=$ is a [transitive](https://morrison-lab.github.io/mcs/chapters/relations.html#def-transitive) relation.

> **NOTE:**
>
> **Theorem 2 (Substituting equivalent expressions)** If $a = b$, then for any function $f(x)$, $f(a) = f(b)$

> **NOTE:**
>
> **Definition 1 (Identity)** An **identity** [\[1\]](#ref-wikipedia_identity_mathematics) is an equation between two expressions that holds for every value of its variables in a stated [set](https://morrison-lab.github.io/mcs/sets.html#def-set), such as the [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers).

> **NOTE:**
>
> **Example 1 (An identity, and an equation that is not one)**
>
> - $2(x + 1) = 2x + 2$ is an identity: it holds for every real $x$. For example, at $x = 3$, both sides equal $8$.
> - $x + 1 = 3$ is not an identity: it holds at $x = 2$, but at $x = 0$ the left side is $1$ and the right side is $3$.

# 2 Inequalities

> **NOTE:**
>
> **Definition 2 (Strict inequalities)** For [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $a$ and $b$, $a < b$ (“$a$ is less than $b$”) and $a > b$ (“$a$ is greater than $b$”) are **strict inequalities** [\[2\]](#ref-wikipedia_inequality_mathematics).

> **NOTE:**
>
> **Definition 3 (Non-strict inequalities)** For [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $a$ and $b$, the **non-strict inequalities** also allow equality, unlike the strict inequalities ([Definition 2](#def-strict-inequality)):
>
> - $a \le b$ means $a < b$ or $a = b$;
> - $a \ge b$ means $a > b$ or $a = b$.

> **NOTE:**
>
> **Example 2 (Strict and non-strict inequalities)**
>
> - $3 \le 3$ is true, because $3 = 3$, but $3 < 3$ is false.
> - $2 < 3$ and $2 \le 3$ are both true.
> - $4 \ge 5$ is false, because $4 > 5$ and $4 = 5$ are both false.

> **NOTE:**
>
> **Theorem 3 (Strict inequalities are transitive)** If $a < b$ and $b < c$, then $a < c$. That is, $<$ is a [transitive](https://morrison-lab.github.io/mcs/chapters/relations.html#def-transitive) relation.

> **NOTE:**
>
> **Example 3 (Chaining strict inequalities)** Since $1 < 2$ and $2 < 5$, it follows that $1 < 5$.

> **NOTE:**
>
> **Theorem 4 (Non-strict inequalities are transitive)** If $a \le b$ and $b \le c$, then $a \le c$. That is, $\le$ is a [transitive](https://morrison-lab.github.io/mcs/chapters/relations.html#def-transitive) relation.

> **NOTE:**
>
> **Example 4 (Chaining non-strict inequalities)** Since $3 \le 3$ and $3 \le 4$, it follows that $3 \le 4$.

> **NOTE:**
>
> **Theorem 5 (Adding to both sides of an inequality)** If $a<b$, then $a+c < b+c$

> **NOTE:**
>
> **Theorem 6 (Negating both sides of an inequality)** If $a < b$, then: $-a > -b$

> **NOTE:**
>
> **Theorem 7 (Multiplying both sides of an inequality by a positive number)** If $a < b$ and $c > 0$, then $ca < cb$.

> **NOTE:**
>
> **Theorem 8 (Negation is multiplication by** $-1$) $$-a = (-1)*a$$

# 3 Powers, square roots, and absolute values

> **NOTE:**
>
> **Definition 4 (Power)** Let $a$ be a real number and $n$ a [natural number](https://morrison-lab.github.io/mcs/number-systems.html#def-natural-numbers). The $n$th **power** of $a$ is the product of $n$ copies of $a$ [\[3\]](#ref-wikipedia_exponentiation):
>
> $$a^n \stackrel{\text{def}}{=}\underbrace{a \cdot a \cdot\cdots \cdot a}_{n \text{ factors}}$$

> **NOTE:**
>
> **Definition 5 (Base of a power)** In $a^n$ ([Definition 4](#def-power)), $a$ is the **base**.

> **NOTE:**
>
> **Definition 6 (Exponent of a power)** In $a^n$ ([Definition 4](#def-power)), $n$ is the **exponent**.

> **NOTE:**
>
> **Definition 7 (Square)** The second power $a^2$ ([Definition 4](#def-power)) is the **square** of $a$.

> **NOTE:**
>
> **Example 5 (Powers)**
>
> - $$\begin{aligned}
>   2^3 &= 2 \cdot 2 \cdot 2 \\
>   &= 8,
>   \end{aligned}$$
>
>   with base $2$ and exponent $3$.
>
> - $$\begin{aligned}
>   (-3)^2 &= (-3) \cdot(-3) \\
>   &= 9,
>   \end{aligned}$$
>
>   but
>
>   $$\begin{aligned}
>   -3^2 &= -(3^2) \\
>   &= -9:
>   \end{aligned}$$
>
>   the exponent applies only to the $3$.
>
> - $5^0 = 1$.
>
> - $$\begin{aligned}
>   2^{-2} &= \frac{1}{2^2} \\
>   &= \frac{1}{4}.
>   \end{aligned}$$

> **NOTE:**
>
> **Definition 8 (Powers with exponent zero or a negative integer)** For the [exponent](#def-power-exponent) $0$ and negative [integer](https://morrison-lab.github.io/mcs/number-systems.html#def-integers) [exponents](#def-power-exponent):
>
> - $a^0 \stackrel{\text{def}}{=}1$, including $0^0 = 1$ by convention;
> - $a^{-n} \stackrel{\text{def}}{=}\frac{1}{a^n}$, when $a \ne 0$.

> **NOTE:**
>
> *Remark 1* (Powers with real exponents). [Definition 4 in Exponentials and Logarithms](algebra-exponentials.llms.md#def-real-power) extends powers to real exponents when the base is positive.

> **NOTE:**
>
> **Definition 9 (Square root)** For a real number $a \ge 0$, the **square root** of $a$, written $\sqrt{a}$ [\[4\]](#ref-wikipedia_square_root), is the non-negative real number whose square ([Definition 4](#def-power)) is $a$.

> **NOTE:**
>
> **Example 6 (Square roots)**
>
> - $\sqrt{9} = 3$. Although $(-3)^2 = 9$ too, $-3$ is negative, so $\sqrt{9}$ is not $-3$.
> - $\sqrt{0} = 0$.
> - $\sqrt{2} \approx 1.41421$.
> - $\sqrt{-4}$ is not a real number, because no real number squares to $-4$ (see the [Complex numbers](algebra-complex.llms.md#sec-complex-numbers) section).

> **NOTE:**
>
> **Definition 10 (Absolute value of a real number)** The **absolute value** of a real number $a$ [\[5\]](#ref-wikipedia_absolute_value) is
>
> $$\mathopen{}\left|a\right|\mathclose{} \stackrel{\text{def}}{=}\begin{cases}
> a, & a \ge 0 \\
> -a, & a < 0
> \end{cases}$$

> **NOTE:**
>
> **Example 7 (Absolute values)**
>
> - $\mathopen{}\left|2.5\right|\mathclose{} = 2.5$, because $2.5 \ge 0$.
>
> - $$\begin{aligned}
>   \mathopen{}\left|-3\right|\mathclose{} &= -(-3) \\
>   &= 3,
>   \end{aligned}$$
>
>   because $-3 < 0$.
>
> - $\mathopen{}\left|0\right|\mathclose{} = 0$.
>
> - $$\begin{aligned}
>   \mathopen{}\left|-3\right|\mathclose{} &= 3 \\
>   &= \sqrt{9} \\
>   &= \sqrt{(-3)^2}:
>   \end{aligned}$$
>
>   for every real $a$, $\mathopen{}\left|a\right|\mathclose{} = \sqrt{a^2}$ ([Definition 9](#def-square-root)).
>
> - $\mathopen{}\left|x - 1\right|\mathclose{} < 1$ says that $x$ is less than $1$ away from $1$, that is, $0 < x < 2$.

> **NOTE:**
>
> *Remark 2* (Absolute value as distance). For real numbers $a$ and $b$, $\mathopen{}\left|a - b\right|\mathclose{}$ is the distance between $a$ and $b$ on the number line.

# 4 Signed and unsigned differences

> **NOTE:**
>
> **Exercise 1 (Subtracting in both orders)** Subtract $5$ from $2$, and then subtract $2$ from $5$.
>
> How do the two answers compare?

> **NOTE:**
>
> *Solution 1*. $$\begin{aligned}
> 2 - 5 &= -3
> \\
> 5 - 2 &= 3
> \end{aligned}
> \tag{1}$$
>
> The two answers have the same [absolute value](#def-absolute-value), $3$. Their signs differ.

> **NOTE:**
>
> **Definition 11 (Signed difference)** The **signed difference** of a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $x_1$ from a real number $x_2$, also called the **signed arithmetic difference**, is their difference [\[6\]](#ref-wiktionary_difference), [\[7\]](#ref-wikipedia_subtraction) with its sign kept [\[8\]](#ref-wiktionary_signed):
>
> $$\text{signed difference of } x_1 \text{ from } x_2 \stackrel{\text{def}}{=}x_1 - x_2,
> \quad \forall x_1, x_2 \in \mathbb{R}.
> \tag{2}$$

> **NOTE:**
>
> **Example 8 (The sign says which number is larger)** The [signed difference](#def-signed-difference) of $2$ from $5$ is $2 - 5 = -3$: it is negative, because $2$ is less than $5$. The signed difference of $5$ from $2$ is $5 - 2 = 3$: it is positive, because $5$ is greater than $2$.
>
> In [Figure 1](#fig-signed-difference), each arrow starts at the number subtracted and ends at the other number, so the arrow of a negative signed difference goes left and the arrow of a positive one goes right.
>
> Show code
>
> ``` downlit
> differences <- tibble::tribble(
>   ~subtracted, ~other, ~subtraction,
>   5, 2, "2 - 5 = -3",
>   2, 5, "5 - 2 = 3"
> ) |>
>   labelled::set_variable_labels(
>     subtracted = "Number line",
>     subtraction = "Signed difference"
>   )
>
> arrow_size <- grid::unit(0.3, "cm")
> arrow_head <- grid::arrow(length = arrow_size)
> axis_limits <- c(0, 7)
>
> differences |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = subtracted,
>     xend = other,
>     y = subtraction,
>     yend = subtraction
>   ) +
>   ggplot2::geom_segment(arrow = arrow_head, linewidth = 1) +
>   ggplot2::scale_x_continuous(limits = axis_limits, n.breaks = 8)
> ```
>
> > **NOTE:**
> >
> > [![Two horizontal arrows over a number line from 0 to 7. The arrow for 2 - 5 = -3 starts at 5 and points left to 2. The arrow for 5 - 2 = 3 starts at 2 and points right to 5. The arrows have the same length.](algebra-basics_files/figure-html/fig-signed-difference-1.png)](algebra-basics_files/figure-html/fig-signed-difference-1.png "Figure 1: The signed differences 2 - 5 and 5 - 2 as arrows on a number line: they have the same length and point in opposite directions")
> >
> > Figure 1: The signed differences 2 - 5 and 5 - 2 as arrows on a number line: they have the same length and point in opposite directions

> **NOTE:**
>
> **Definition 12 (Unsigned difference)** The **unsigned difference** of two [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $x_1$ and $x_2$, also called the **unsigned arithmetic difference** or the **absolute difference**, is their difference [\[6\]](#ref-wiktionary_difference) without its sign [\[9\]](#ref-wiktionary_unsigned), which is the [absolute value](#def-absolute-value) of their [signed difference](#def-signed-difference) [\[10\]](#ref-wikipedia_absolute_difference):
>
> $$\text{unsigned difference of } x_1 \text{ and } x_2 \stackrel{\text{def}}{=}\mathopen{}\left|x_1 - x_2\right|\mathclose{},
> \quad \forall x_1, x_2 \in \mathbb{R}.
> \tag{3}$$

> **NOTE:**
>
> **Example 9 (The unsigned difference drops the sign)** The [signed difference](#def-signed-difference) of $2$ from $5$ is $-3$, so the [unsigned difference](#def-unsigned-difference) of $2$ and $5$ is
>
> $$\begin{aligned}
> \mathopen{}\left|2 - 5\right|\mathclose{} &= \mathopen{}\left|-3\right|\mathclose{}
> && \text{(subtract)}
> \\
> &= 3.
> && \text{(}\href{#def-absolute-value}{\text{Definition~10}}\text{)}
> \end{aligned}
> \tag{4}$$
>
> [Figure 2](#fig-unsigned-difference) subtracts $5$ from each number on the horizontal axis. The two [graphs](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) agree wherever that number is at least $5$, and below $5$ each one is the negative of the other.
>
> Show code
>
> ``` downlit
> grid_x <- seq(0, 8, length.out = 201)
>
> both_kinds <- tibble::tibble(number = grid_x) |>
>   dplyr::mutate(signed = number - 5, unsigned = abs(signed)) |>
>   dplyr::rename("Signed, x - 5" = signed, "Unsigned, |x - 5|" = unsigned) |>
>   tidyr::pivot_longer(-number, names_to = "kind", values_to = "difference") |>
>   labelled::set_variable_labels(
>     number = "Number, x",
>     difference = "Difference",
>     kind = "Difference"
>   )
>
> both_kinds |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = number, y = difference, colour = kind, linetype = kind) +
>   ggplot2::geom_line(linewidth = 1) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Two graphs for x from 0 to 8. The signed difference is a straight line that rises from -5 through 0 at x = 5 to 3. The unsigned difference is a V that falls from 5 to 0 at x = 5 and then rises to 3, lying on top of the line from x = 5 on.](algebra-basics_files/figure-html/fig-unsigned-difference-1.png)](algebra-basics_files/figure-html/fig-unsigned-difference-1.png "Figure 2: The signed difference x - 5 and the unsigned difference |x - 5| for each number x from 0 to 8")
> >
> > Figure 2: The signed difference x - 5 and the unsigned difference \|x - 5\| for each number x from 0 to 8

> **NOTE:**
>
> **Theorem 9 (Swapping two numbers reverses the sign of their signed difference and keeps their unsigned difference)** Swapping two [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $x_1$ and $x_2$ negates their [signed difference](#def-signed-difference) and does not change their [unsigned difference](#def-unsigned-difference):
>
> $$\begin{aligned}
> x_2 - x_1 &= -{\mathopen{}\left(x_1 - x_2\right)\mathclose{}},
> && \forall x_1, x_2 \in \mathbb{R}
> \\
> \mathopen{}\left|x_2 - x_1\right|\mathclose{} &= \mathopen{}\left|x_1 - x_2\right|\mathclose{},
> && \forall x_1, x_2 \in \mathbb{R}
> \end{aligned}
> \tag{5}$$

> **NOTE:**
>
> *Proof*. Let $x_1, x_2 \in \mathbb{R}$. For the [signed difference](#def-signed-difference), distribute the minus sign:
>
> $$\begin{aligned}
> -{\mathopen{}\left(x_1 - x_2\right)\mathclose{}}
> &= -x_1 + x_2
> && \text{(distribute)}
> \\
> &= x_2 - x_1
> && \text{(reorder the sum)}
> \end{aligned}
> \tag{6}$$
>
> For the [unsigned difference](#def-unsigned-difference):
>
> $$\begin{aligned}
> \mathopen{}\left|x_2 - x_1\right|\mathclose{}
> &= \mathopen{}\left|-{\mathopen{}\left(x_1 - x_2\right)\mathclose{}}\right|\mathclose{}
> && \text{(}\href{#eq-difference-order-signed}{\text{Equation~6}}\text{)}
> \\
> &= \mathopen{}\left|x_1 - x_2\right|\mathclose{}
> && \text{(}\href{#def-absolute-value}{\text{Definition~10}}\text{)}
> \end{aligned}
> \tag{7}$$
>
> The last step uses the definition of [absolute value](#def-absolute-value): of a nonzero number and its negative, one is positive, and that positive number is the absolute value of both. If the number is $0$, so is its negative, and both absolute values are $0$.

> **NOTE:**
>
> **Example 10 (Subtracting in either order)** By [Theorem 9](#thm-difference-order), the [signed difference](#def-signed-difference) of $5$ from $2$ is the negative of the signed difference of $2$ from $5$, and the [unsigned difference](#def-unsigned-difference) is the same in both orders:
>
> $$\begin{aligned}
> 5 - 2 &= -{\mathopen{}\left(2 - 5\right)\mathclose{}}
> && \text{(}\href{#thm-difference-order}{\text{Theorem~9}}\text{)}
> \\
> &= 3
> && \text{(arithmetic)}
> \\
> \mathopen{}\left|5 - 2\right|\mathclose{} &= \mathopen{}\left|2 - 5\right|\mathclose{}
> && \text{(}\href{#thm-difference-order}{\text{Theorem~9}}\text{)}
> \\
> &= 3
> && \text{(}\href{#def-absolute-value}{\text{Definition~10}}\text{)}
> \end{aligned}
> \tag{8}$$
>
> [Figure 3](#fig-difference-order) draws both orders for every number from $0$ to $8$ and the fixed number $5$. The two signed differences reflect each other across the horizontal axis, and the two unsigned differences have one [graph](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph).
>
> Show code
>
> ``` downlit
> grid_x <- seq(0, 8, length.out = 201)
>
> both_orders <- tibble::tibble(number = grid_x) |>
>   dplyr::mutate(
>     "5 subtracted from x" = number - 5,
>     "x subtracted from 5" = 5 - number
>   ) |>
>   tidyr::pivot_longer(-number, names_to = "order", values_to = "Signed") |>
>   dplyr::mutate(Unsigned = abs(Signed)) |>
>   tidyr::pivot_longer(
>     Signed:Unsigned,
>     names_to = "kind",
>     values_to = "difference"
>   ) |>
>   labelled::set_variable_labels(
>     number = "Number, x",
>     difference = "Difference",
>     order = "Order"
>   )
>
> both_orders |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = number, y = difference, colour = order, linetype = order) +
>   ggplot2::geom_line(linewidth = 1) +
>   ggplot2::facet_wrap(ggplot2::vars(kind)) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Two panels for x from 0 to 8. In the signed panel, one line rises and the other falls, and they cross at height 0 where x = 5. In the unsigned panel, both orders draw the same V, which touches height 0 at x = 5.](algebra-basics_files/figure-html/fig-difference-order-1.png)](algebra-basics_files/figure-html/fig-difference-order-1.png "Figure 3: Differences between a number x and 5, subtracted in each order: the order matters only when the difference is signed")
> >
> > Figure 3: Differences between a number x and 5, subtracted in each order: the order matters only when the difference is signed

# 5 Percent

The word “percent” comes from the Latin “per centum”; “centum” is Latin for 100, so “percent” means “per hundred” [\[11\]](#ref-wikipedia_percentage).

> **NOTE:**
>
> **Definition 13 (Percent)** For a real number $x$, “$x$ **percent**”, written $x\%$, means $x / 100$ [\[11\]](#ref-wikipedia_percentage):
>
> $$x\% \stackrel{\text{def}}{=}\frac{x}{100}$$
>
> The percent sign “%” is a shorthand for “$/100$”.

> **NOTE:**
>
> **Example 11 (Ten percent is one tenth)** Contrary to what you may have learned previously, the equality $10\% = 0.1$ is true and correct, just as $10 \text{kg} = 10,000 \text{g}$ is true and correct:
>
> $$\begin{aligned}
> 10\% &= \frac{10}{100}
> && \text{(definition of percent)}
> \\ &= 0.1
> && \text{(divide)}
> \end{aligned}$$

You are welcome to switch between decimal and percent notation freely; just make sure you execute it correctly.

# 6 Minimum, maximum, argmin and argmax

> **NOTE:**
>
> **Exercise 2 (Smallest value, and where it occurs)**
>
> 1.  Let $f(x) = (x - 2)^2 + 1$ for every $x \in \mathbb{R}$. What is the smallest value $f$ takes, and at which $x$ does it take that value?
> 2.  Now let $g(x) = (x - 2)^2 + 1$ only for $x \in \mathopen{}\left\{0, 1, 3, 4\right\}\mathclose{}$. What is the smallest value $g$ takes, and at which $x$ does it take that value?

> **NOTE:**
>
> *Solution 2*.
>
> 1.  The square of a real number is never negative, so $(x - 2)^2 \ge 0$ for every $x$, and therefore $f(x) \ge 0 + 1 = 1$. The square is $0$ only when $x - 2 = 0$, that is, when $x = 2$, and there $f(2) = 1$. So the smallest value of $f$ is $1$, and $x = 2$ is the only input where $f$ takes it.
>
> 2.  Evaluate $g$ at each of its four inputs:
>
>     | $x$    | $0$ | $1$ | $3$ | $4$ |
>     |--------|-----|-----|-----|-----|
>     | $g(x)$ | $5$ | $2$ | $2$ | $5$ |
>
>     The smallest value of $g$ is $2$, and $g$ takes it at two inputs, $x = 1$ and $x = 3$. The answer to “where?” is the set $\mathopen{}\left\{1, 3\right\}\mathclose{}$, not a single number.

> **NOTE:**
>
> **Definition 14 (Minimum)** Let $A \subseteq \mathbb{R}$. A number $m$ is the **minimum** of $A$ [\[12\]](#ref-wikipedia_maxima_and_minima), written $\min A$, if $m \in A$ and $m \le a$ for all $a \in A$.

> **NOTE:**
>
> *Remark 3* (Not every set has a minimum). The set $\mathopen{}\left\{3, 1, 4\right\}\mathclose{}$ has minimum $1$, and the [interval](https://morrison-lab.github.io/mcs/sets.html#def-interval) $[0, 1]$ has minimum $0$. The interval $(0, 1]$ has no minimum: every element $a$ of it has a smaller element, $a/2$, also in it.

> **NOTE:**
>
> **Definition 15 (Maximum)** Let $A \subseteq \mathbb{R}$. A number $M$ is the **maximum** of $A$ [\[12\]](#ref-wikipedia_maxima_and_minima), written $\max A$, if $M \in A$ and $a \le M$ for all $a \in A$.

> **NOTE:**
>
> **Example 12 (A maximum, and a set without one)**
>
> - $\max \mathopen{}\left\{-2, 5, 0\right\}\mathclose{} = 5$: $5$ is in the set, and $-2 \le 5$, $5 \le 5$, $0 \le 5$.
> - The interval $[0, 1)$ has no maximum. For any $a \in [0, 1)$, the number $\tfrac{a + 1}{2}$ is also in $[0, 1)$, and it is larger than $a$, since $\tfrac{a + 1}{2} > a$ exactly when $a < 1$. So no element of $[0, 1)$ is at least as large as every element.

> **NOTE:**
>
> **Definition 16 (Argmin)** Let $f : A \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function). The **argmin** of $f$ over $A$ [\[13\]](#ref-wikipedia_arg_max) is the set of inputs where $f$ takes its smallest value:
>
> $$\arg \min_{x \in A} f(x) \stackrel{\text{def}}{=}\mathopen{}\left\{x \in A : \forall a \in A,\ f(x) \le f(a)\right\}\mathclose{}$$
>
> When this set has exactly one element $\hat{x}$, we write $\hat{x} = \arg \min_{x \in A} f(x)$.

> **NOTE:**
>
> *Remark 4* (Smallest value versus where it occurs). The smallest value itself is $\min f(A)$, the minimum ([Definition 14](#def-minimum)) of the [image](https://morrison-lab.github.io/mcs/functions.html#def-image) of $f$, and the argmin is where that value is attained. For example, let $f(x) = x^2$ on $A = \mathopen{}\left\{-1, 0, 2\right\}\mathclose{}$. The image is $f(A) = \mathopen{}\left\{1, 0, 4\right\}\mathclose{}$, so the smallest value is $\min f(A) = 0$, and $\arg \min_{x \in A} f(x) = \mathopen{}\left\{0\right\}\mathclose{}$.
>
> The argmin is empty when $f$ has no smallest value, for example $f(x) = x$ on $(0, 1]$.

> **NOTE:**
>
> **Definition 17 (Argmax)** Let $f : A \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function). The **argmax** of $f$ over $A$ [\[13\]](#ref-wikipedia_arg_max) is the set of inputs where $f$ takes its largest value:
>
> $$\arg \max_{x \in A} f(x) \stackrel{\text{def}}{=}\mathopen{}\left\{x \in A : \forall a \in A,\ f(a) \le f(x)\right\}\mathclose{}$$
>
> When this set has exactly one element $\hat{x}$, we write $\hat{x} = \arg \max_{x \in A} f(x)$.

> **NOTE:**
>
> **Example 13 (An argmax with two points, and an empty one)**
>
> - Let $g(x) = x^2$ on $A = \mathopen{}\left\{-2, 0, 1, 2\right\}\mathclose{}$. The values are $g(-2) = 4$, $g(0) = 0$, $g(1) = 1$ and $g(2) = 4$, so the largest value is $4$ and $\arg \max_{x \in A} g(x) = \mathopen{}\left\{-2, 2\right\}\mathclose{}$. This argmax has two elements, so it is not written as a single $\hat{x}$.
> - Let $f(x) = x$ on $[0, 1)$. As in [Example 12](#exm-maximum), for every input $x$ the input $\tfrac{x + 1}{2}$ has a larger value, so no input attains a largest value, and $\arg \max_{x \in [0, 1)} f(x)$ is the [empty set](https://morrison-lab.github.io/mcs/sets.html#def-empty-set).

> **NOTE:**
>
> **Exercise 3 (The argmax of a quadratic)** Let $g(x) = x(4 - x)$ for $x \in [0, 4]$. Find the [argmax](#def-argmax) of $g$ over $[0, 4]$.

> **NOTE:**
>
> *Solution 3*. Completing the [square](algebra-basics.llms.md#def-square) gives
>
> $$\begin{aligned}
> g(x) &= 4x - x^2 \\
> &= 4 - (x - 2)^2.
> \end{aligned}$$
>
> The square $(x - 2)^2$ is never negative and is $0$ only at $x = 2$, so $g(x) \le 4 = g(2)$ for every $x \in [0, 4]$, with equality only at $x = 2$. So $\arg \max_{x \in [0, 4]} g(x) = \mathopen{}\left\{2\right\}\mathclose{}$.

> **NOTE:**
>
> **Exercise 4 (The argmax of a scaled quadratic)** Let $f(x) = 5\,x(4 - x)$ for $x \in [0, 4]$. Find the [argmax](#def-argmax) of $f$ over $[0, 4]$.

> **NOTE:**
>
> *Solution 4*. Completing the [square](algebra-basics.llms.md#def-square) gives
>
> $$\begin{aligned}
> f(x) &= 5\,(4x - x^2) \\
> &= 20 - 5\,(x - 2)^2.
> \end{aligned}$$
>
> The square $(x - 2)^2$ is never negative and is $0$ only at $x = 2$, so $f(x) \le 20 = f(2)$ for every $x \in [0, 4]$, with equality only at $x = 2$. So $\arg \max_{x \in [0, 4]} f(x) = \mathopen{}\left\{2\right\}\mathclose{}$.

> **NOTE:**
>
> **Theorem 10 (A positive multiple has the same argmax)** Let $g : A \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) and let $c > 0$. Then
>
> $$\arg \max_{x \in A} c\,g(x) = \arg \max_{x \in A} g(x).$$

> **NOTE:**
>
> *Proof*. Let $x^* \in A$. By [Definition 17](#def-argmax), $x^*$ is in the [argmax](#def-argmax) of $c\,g$ [if and only if](https://morrison-lab.github.io/mcs/proof-writing.html#def-iff) $c\,g(a) \le c\,g(x^*)$ for every $a \in A$.
>
> Suppose $g(a) \le g(x^*)$. If $g(a) = g(x^*)$, then $c\,g(a) = c\,g(x^*)$. If $g(a) < g(x^*)$, then $c\,g(a) < c\,g(x^*)$ by [Theorem 7](#thm-mult-ineq). Either way, $c\,g(a) \le c\,g(x^*)$.
>
> Conversely, suppose $c\,g(a) \le c\,g(x^*)$. Since $1/c > 0$ and $(1/c)\,(c\,g) = g$, the same reasoning applied to the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $c\,g$ and the multiple $1/c$ gives $g(a) \le g(x^*)$.
>
> So $c\,g(a) \le c\,g(x^*)$ for every $a \in A$ if and only if $g(a) \le g(x^*)$ for every $a \in A$. Hence $x^*$ is in the argmax of $c\,g$ exactly when it is in the argmax of $g$.

> **NOTE:**
>
> **Example 14 (A quadratic and its positive multiple)** With $g(x) = x(4 - x)$ of [Exercise 3](#exr-argmax-quadratic) and $f = 5\,g$ of [Exercise 4](#exr-argmax-scaled-quadratic), [Theorem 10](#thm-argmax-positive-multiple) (with $c = 5$) gives $\arg \max_{x \in [0, 4]} f(x) = \arg \max_{x \in [0, 4]} g(x) = \mathopen{}\left\{2\right\}\mathclose{}$, the same [argmax](#def-argmax) as the exercises found. The largest [values](https://morrison-lab.github.io/mcs/functions.html#def-value) differ, $f(2) = 20$ and $g(2) = 4$, so only the argmax is unchanged by the multiple.

> **NOTE:**
>
> **Definition 18 (Positive part of a function)** Let $S$ be a [set](https://morrison-lab.github.io/mcs/sets.html#def-set), and let $f : S \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function). The **positive part** of $f$ is the non-negative function
>
> $$f^{+}(s) \stackrel{\text{def}}{=}\max\mathopen{}\left\{f(s), 0\right\}\mathclose{}.$$

> **NOTE:**
>
> **Example 15 (The positive part of the identity function)** For $f(x) = x$ on $\mathbb{R}$, the [positive part](#def-positive-negative-parts) is $f^{+}(x) = \max\mathopen{}\left\{x, 0\right\}\mathclose{}$. At $x = 3$, $f^{+}(3) = \max\mathopen{}\left\{3, 0\right\}\mathclose{} = 3$, and at $x = -2$, $f^{+}(-2) = \max\mathopen{}\left\{-2, 0\right\}\mathclose{} = 0$.

> **NOTE:**
>
> **Definition 19 (Negative part of a function)** For $f$ as in [Definition 18](#def-positive-negative-parts), the **negative part** of $f$ is the non-negative [function](https://morrison-lab.github.io/mcs/functions.html#def-function)
>
> $$f^{-}(s) \stackrel{\text{def}}{=}\max\mathopen{}\left\{-f(s), 0\right\}\mathclose{}.$$

> **NOTE:**
>
> **Example 16 (The negative part of the identity function)** For $f(x) = x$ on $\mathbb{R}$, the [negative part](#def-negative-part) is $f^{-}(x) = \max\mathopen{}\left\{-x, 0\right\}\mathclose{}$. At $x = 3$, $f^{-}(3) = \max\mathopen{}\left\{-3, 0\right\}\mathclose{} = 0$, and at $x = -2$, $f^{-}(-2) = \max\mathopen{}\left\{2, 0\right\}\mathclose{} = 2$.

> **NOTE:**
>
> **Example 17 (The rises and falls of Lake Huron)** The [`LakeHuron`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/LakeHuron.html) data in R give the level of Lake Huron, in feet, once a year from 1875 to 1972. Let $S$ be the [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of years from 1876 to 1972. For a year $s$ in $S$, let $f(s)$ be the level in year $s$ minus the level in the year before.
>
> The [positive part](#def-positive-negative-parts) $f^{+}(s)$ is how far the lake rose in year $s$, and the [negative part](#def-negative-part) $f^{-}(s)$ is how far it fell:
>
> - The largest rise was in 1960, with $f(1960) = 1.97$. So $f^{+}(1960) = 1.97$ and $f^{-}(1960) = 0$.
> - The largest fall was in 1931, with $f(1931) = -2.1$. So $f^{+}(1931) = 0$ and $f^{-}(1931) = 2.1$.
>
> The change in each year is the positive part minus the negative part:
>
> - If the lake rose or stayed level, the negative part is zero, and the change equals the positive part.
> - If the lake fell, the positive part is zero, and the change is the negative part with a minus sign.
>
> Add up the changes of all the years, in feet:
>
> $$\begin{aligned}
> \sum_{s \in S} f(s)
> &= \sum_{s \in S} f^{+}(s) - \sum_{s \in S} f^{-}(s)
> && \text{(positive and negative parts)}
> \\
> &= 28.19 - 28.61
> && \text{(add each kind)}
> \\
> &= -0.42.
> && \text{(subtract)}
> \end{aligned}
> \tag{9}$$
>
> The lake rose by 28.19 feet in all and fell by 28.61 feet in all. It ended only 0.42 feet below its first level, going from 580.38 feet in 1875 to 579.96 feet in 1972. [Figure 4](#fig-parts-lake-huron) shows the change in each year.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > level_changes <- diff(datasets::LakeHuron) |>
> >   as.numeric()
> > direction_names <- c("rise", "fall")
> > directions <- ifelse(level_changes > 0, "rise", "fall") |>
> >   factor(levels = direction_names)
> > lake_changes <- tibble::tibble(
> >   year = 1876:1972,
> >   change = level_changes,
> >   direction = directions
> > )
> > direction_colors <- c(
> >   rise = "steelblue",
> >   fall = "darkorange"
> > )
> > year_label <- "Year"
> > change_label <- "Change in level (feet)"
> >
> > lake_changes |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = year,
> >     y = change,
> >     fill = direction
> >   ) +
> >   ggplot2::geom_col() +
> >   ggplot2::geom_hline(yintercept = 0) +
> >   ggplot2::scale_fill_manual(values = direction_colors) +
> >   ggplot2::labs(fill = NULL) +
> >   ggplot2::xlab(year_label) +
> >   ggplot2::ylab(change_label) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > # the level of Lake Huron in each year from 1875 to 1972, in feet
> > levels = [
> >     580.38, 581.86, 580.97, 580.80, 579.79, 580.39, 580.42, 580.82,
> >     581.40, 581.32, 581.44, 581.68, 581.17, 580.53, 580.01, 579.91,
> >     579.14, 579.16, 579.55, 579.67, 578.44, 578.24, 579.10, 579.09,
> >     579.35, 578.82, 579.32, 579.01, 579.00, 579.80, 579.83, 579.72,
> >     579.89, 580.01, 579.37, 578.69, 578.19, 578.67, 579.55, 578.92,
> >     578.09, 579.37, 580.13, 580.14, 579.51, 579.24, 578.66, 578.86,
> >     578.05, 577.79, 576.75, 576.75, 577.82, 578.64, 580.58, 579.48,
> >     577.38, 576.90, 576.94, 576.24, 576.84, 576.85, 576.90, 577.79,
> >     578.18, 577.51, 577.23, 578.42, 579.61, 579.05, 579.26, 579.22,
> >     579.38, 579.10, 577.95, 578.12, 579.75, 580.85, 580.41, 579.96,
> >     579.61, 578.76, 578.18, 577.21, 577.13, 579.10, 578.25, 577.91,
> >     576.89, 575.96, 576.80, 577.68, 578.38, 578.52, 579.74, 579.31,
> >     579.89, 579.96,
> > ]
> > years = range(1876, 1973)
> > later_levels = levels[1:]
> > earlier_levels = levels[:-1]
> > changes = [
> >     later - earlier
> >     for later, earlier in zip(later_levels, earlier_levels, strict=True)
> > ]
> > rises = [max(change, 0) for change in changes]
> > falls = [max(-change, 0) for change in changes]
> > falls_below = [-fall for fall in falls]
> >
> > fig, ax = plt.subplots(figsize=(7, 3.8), layout="constrained")
> > rise_bars = ax.bar(years, rises, color="steelblue", label="rise")
> > fall_bars = ax.bar(
> >     years, falls_below, color="darkorange", label="fall"
> > )
> > zero_line = ax.axhline(0, color="black", linewidth=1)
> > ax.set_xlabel("Year")
> > ax.set_ylabel("Change in level (feet)")
> > legend = fig.legend(loc="outside lower center", ncols=2)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Bars for the years 1876 to 1972 on a horizontal line at 0. Blue bars above the line are rises and orange bars below it are falls. Rises and falls alternate in short runs. The tallest blue bar is about 2 feet, in 1960, and the longest orange bar is about 2.1 feet, in 1931.](algebra-basics_files/figure-html/parts-lake-huron-r-1.png)](algebra-basics_files/figure-html/parts-lake-huron-r-1.png "Figure 4: The change in the level of Lake Huron in each year. A bar above 0 is f^{+}(s), and a bar below 0 reaches down to -f^{-}(s).")
> >
> > ## Python
> >
> > [![Bars for the years 1876 to 1972 on a horizontal line at 0. Blue bars above the line are rises and orange bars below it are falls. Rises and falls alternate in short runs. The tallest blue bar is about 2 feet, in 1960, and the longest orange bar is about 2.1 feet, in 1931.](algebra-basics_files/figure-html/parts-lake-huron-python-1.png)](algebra-basics_files/figure-html/parts-lake-huron-python-1.png "Figure 4: The change in the level of Lake Huron in each year. A bar above 0 is f^{+}(s), and a bar below 0 reaches down to -f^{-}(s).")
> >
> > Figure 4: The change in the level of Lake Huron in each year. A bar above $0$ is $f^{+}(s)$, and a bar below $0$ reaches down to $-f^{-}(s)$.

# 7 Global and local minimizers

> **NOTE:**
>
> **Exercise 5 (A dip that is not the bottom)** Let $f(x) = x^3 - 3x$ for $x \in \mathbb{R}$.
>
> 1.  Factor $f(x) - f(1)$ completely.
> 2.  Use part 1 to compare $f(x)$ with $f(1)$ for every $x$ in the interval $(0, 2)$. Is $f(x)$ larger than, smaller than, or equal to $f(1)$, and for which $x$?
> 3.  Compute $f(-3)$. Is $f(1)$ the smallest value $f$ takes on all of $\mathbb{R}$?
> 4.  Does $f$ take a smallest value anywhere on $\mathbb{R}$?

> **NOTE:**
>
> *Solution 5*.
>
> 1.  Since
>
>     $$\begin{aligned}
>     f(1) &= 1 - 3 \\
>     &= -2,
>     \end{aligned}$$
>
>     so
>
>     $$\begin{aligned}
>     f(x) - f(1) &= x^3 - 3x + 2
>     \\ &= (x - 1)(x^2 + x - 2)
>     \\ &= (x - 1)(x - 1)(x + 2)
>     \\ &= (x - 1)^2 (x + 2).
>     \end{aligned}$$
>
> 2.  For $x \in (0, 2)$, $(x - 1)^2 \ge 0$ and $x + 2 > 0$, so their product is at least $0$. By part 1, $f(x) - f(1) \ge 0$, that is, $f(x) \ge f(1)$. So $f(x)$ is never smaller than $f(1)$ on $(0, 2)$. It equals $f(1)$ only when $(x - 1)^2 = 0$, that is, only at $x = 1$, and it is larger than $f(1)$ at every other $x \in (0, 2)$.
>
> 3.  $$\begin{aligned}
>     f(-3) &= -27 + 9 \\
>     &= -18.
>     \end{aligned}$$
>
>     Since $-18 < -2 = f(1)$, $f(1)$ is not the smallest value of $f$ on $\mathbb{R}$.
>
> 4.  No. For each $n \ge 2$,
>
>     $$\begin{aligned}
>     f(-n) &= -n^3 + 3n \\
>     &= -n(n^2 - 3) \\
>     &\le -n,
>     \end{aligned}$$
>
>     so no value of $f$ is smaller than all the others: for any $x$, picking $n \ge 2$ with $-n < f(x)$ gives $f(-n) < f(x)$.

> **NOTE:**
>
> **Definition 20 (Global minimizer)** Let $A \subseteq \mathbb{R}^p$ and let $f : A \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function). A point $x^* \in A$ is a **global minimizer** of $f$ over $A$ if $f(x^*) \le f(x)$ for all $x \in A$.

> **NOTE:**
>
> *Remark 5* (Global minimizers form the argmin). The global minimizers of $f$ are exactly the elements of $\arg \min_{x \in A} f(x)$ ([Definition 16](#def-argmin)). A function can have more than one global minimizer. For example, $f(x) = (x^2 - 1)^2$ on $\mathbb{R}$ satisfies $f(x) \ge 0$ for every $x$, and $f(x) = 0$ exactly when $x = -1$ or $x = 1$, so its global minimizers are $-1$ and $1$, and $\arg \min_{x \in \mathbb{R}} f(x) = \mathopen{}\left\{-1, 1\right\}\mathclose{}$.

> **NOTE:**
>
> **Definition 21 (Local minimizer)** Let $A \subseteq \mathbb{R}^p$ and let $f : A \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function). A point $x^* \in A$ is a **local minimizer** of $f$ if there is a number $\delta> 0$ such that $f(x^*) \le f(x)$ [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $x \in A$ in the [open ball](https://morrison-lab.github.io/vcods/vector-calculus-hessian.html#def-ball) ${B_{\delta}\mathopen{}\left(x^*\right)\mathclose{}}$ of radius $\delta$ around $x^*$.

> **NOTE:**
>
> *Remark 6* (Local and global minimizers). For $p = 1$, $\mathopen{}\left\lVert x - x^*\right\rVert\mathclose{} = \mathopen{}\left|x - x^*\right|\mathclose{}$. For example, with $x^* = 1$ and $\delta= 1$, the condition $\mathopen{}\left|x - 1\right|\mathclose{} < 1$ means $0 < x < 2$.
>
> Every [global minimizer](#def-global-minimizer) is a [local minimizer](#def-local-minimizer): take any $\delta> 0$. For example, $x^* = 0$ is a global minimizer of $f(x) = x^2$ on $\mathbb{R}$, so it is also a local minimizer.
>
> The [converse](https://morrison-lab.github.io/mcs/proof-writing.html#def-converse) fails. In [Exercise 5](#exr-local-vs-global-min), $x^* = 1$ is a local minimizer of $f(x) = x^3 - 3x$ (take $\delta= 1$), but not a global one.

> **NOTE:**
>
> **Example 18 (A point that is not a local minimizer)** For $f(x) = x^3 - 3x$, the point $x = -1$ is not a local minimizer. For any $t$,
>
> $$\begin{aligned}
> f(-1 + t)
> &= (-1 + t)^3 - 3(-1 + t)
> && \text{(substitute)}
> \\
> &= (-1 + 3t - 3t^2 + t^3) - 3(-1 + t)
> && \text{(expand the cube)}
> \\
> &= -1 + 3t - 3t^2 + t^3 + 3 - 3t
> && \text{(multiply } -3 \text{ into the parentheses)}
> \\
> &= 2 - 3t^2 + t^3
> && \text{(} 3t - 3t = 0 \text{ and } -1 + 3 = 2 \text{)}
> \\
> &= 2 + t^2 (t - 3)
> && \text{(factor out } t^2 \text{)}
> \\
> &= f(-1) + t^2 (t - 3),
> && \text{(} f(-1) = (-1)^3 - 3(-1) \text{, which equals } 2 \text{)}
> \end{aligned}$$
>
> and $t^2 (t - 3) < 0$ whenever $t \ne 0$ and $t < 3$. So whatever $\delta> 0$ is, the point $x = -1 + t$ with $t = \min\mathopen{}\left\{\delta/ 2, 1\right\}\mathclose{}$ satisfies $\mathopen{}\left|x - (-1)\right|\mathclose{} < \delta$ and $f(x) < f(-1)$. For example,
>
> $$\begin{aligned}
> f(-0.9) &= -0.729 + 2.7 \\
> &= 1.971 \\
> &< 2.
> \end{aligned}$$

# Definitions on this page

- [Definition 1 (Identity)](#def-identity)
- [Definition 2 (Strict inequalities)](#def-strict-inequality)
- [Definition 3 (Non-strict inequalities)](#def-non-strict-inequality)
- [Definition 4 (Power)](#def-power)
- [Definition 5 (Base of a power)](#def-power-base)
- [Definition 6 (Exponent of a power)](#def-power-exponent)
- [Definition 7 (Square)](#def-square)
- [Definition 8 (Powers with exponent zero or a negative integer)](#def-power-integer)
- [Definition 9 (Square root)](#def-square-root)
- [Definition 10 (Absolute value of a real number)](#def-absolute-value)
- [Definition 11 (Signed difference)](#def-signed-difference)
- [Definition 12 (Unsigned difference)](#def-unsigned-difference)
- [Definition 13 (Percent)](#def-percent)
- [Definition 14 (Minimum)](#def-minimum)
- [Definition 15 (Maximum)](#def-maximum)
- [Definition 16 (Argmin)](#def-argmin)
- [Definition 17 (Argmax)](#def-argmax)
- [Definition 18 (Positive part of a function)](#def-positive-negative-parts)
- [Definition 19 (Negative part of a function)](#def-negative-part)
- [Definition 20 (Global minimizer)](#def-global-minimizer)
- [Definition 21 (Local minimizer)](#def-local-minimizer)

Back to top

## References

\[1\]

Wikipedia contributors, “Identity (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Identity_(mathematics)>

\[2\]

Wikipedia contributors, “Inequality (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Inequality_(mathematics)>

\[3\]

Wikipedia contributors, “Exponentiation — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Exponentiation>

\[4\]

Wikipedia contributors, “Square root — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Square_root>

\[5\]

Wikipedia contributors, “Absolute value — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Absolute_value>

\[6\]

Wiktionary contributors, “Difference — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/difference>

\[7\]

Wikipedia contributors, “Subtraction — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Subtraction>

\[8\]

Wiktionary contributors, “Signed — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/signed>

\[9\]

Wiktionary contributors, “Unsigned — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/unsigned>

\[10\]

Wikipedia contributors, “Absolute difference — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Absolute_difference>

\[11\]

Wikipedia contributors, “Percentage — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Percentage>

\[12\]

Wikipedia contributors, “Maxima and minima — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Maxima_and_minima>

\[13\]

Wikipedia contributors, “Arg max — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Arg_max>
