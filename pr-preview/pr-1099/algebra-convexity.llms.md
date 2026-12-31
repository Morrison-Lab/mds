# Convexity, Infimum and Supremum

Code

Published

Last modified: 2026-12-31 07:46:15 (PST)

# 1 Convex functions

> **NOTE:**
>
> **Exercise 1 (A value compared with an average of values)** Let $f(x) = (x - 2)^2$, and take the points $x = 0$ and $y = 4$ with $t = \tfrac{1}{2}$.
>
> 1.  Compute $f(t x + (1 - t) y)$.
> 2.  Compute $t f(x) + (1 - t) f(y)$.
> 3.  Is $f(t x + (1 - t) y) \le t f(x) + (1 - t) f(y)$?

> **NOTE:**
>
> *Solution 1*.
>
> 1.  With $t = \tfrac{1}{2}$,
>
>     $$\begin{aligned}
>     t x + (1 - t) y &= \tfrac{1}{2} \cdot 0 + \tfrac{1}{2} \cdot 4 \\
>     &= 2,
>     \end{aligned}$$
>
>     so
>
>     $$\begin{aligned}
>     f(2) &= (2 - 2)^2 \\
>     &= 0.
>     \end{aligned}$$
>
> 2.  $$\begin{aligned}
>     f(0) &= (0 - 2)^2 \\
>     &= 4
>     \end{aligned}$$
>
>     and
>
>     $$\begin{aligned}
>     f(4) &= (4 - 2)^2 \\
>     &= 4,
>     \end{aligned}$$
>
>     so $\tfrac{1}{2} \cdot 4 + \tfrac{1}{2} \cdot 4 = 4$.
>
> 3.  Yes: $0 \le 4$. The value of $f$ at the midpoint of $0$ and $4$ is below the average of its values at the two endpoints.

> **NOTE:**
>
> **Definition 1 (Line segment)** Let $x, y \in \mathbb{R}^p$. The **line segment** from $x$ to $y$ [\[1\]](#ref-wikipedia_line_segment) is the set of points $$\mathopen{}\left\{t x + (1 - t) y : t \in [0, 1]\right\}\mathclose{}.$$ The value $t = 1$ gives $x$, the value $t = 0$ gives $y$, and $t = \tfrac{1}{2}$ gives the midpoint $\tfrac{1}{2}(x + y)$.

> **NOTE:**
>
> **Example 1 (A line segment in** $\mathbb{R}$) For $p = 1$, $x = 0$ and $y = 4$, the [line segment](#def-line-segment) from $x$ to $y$ is the [interval](https://morrison-lab.github.io/mcs/sets.html#def-interval) $[0, 4]$. The value $t = \tfrac{1}{4}$ gives the point $\tfrac{1}{4} \cdot 0 + \tfrac{3}{4} \cdot 4 = 3$.

> **NOTE:**
>
> **Definition 2 (Chord)** Let $f : \mathbb{R}^p \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function), and let $x, y \in \mathbb{R}^p$. The **chord** of $f$ from $x$ to $y$ [\[2\]](#ref-wikipedia_chord_geometry) is the line segment ([Definition 1](#def-line-segment)) in $\mathbb{R}^{p+1}$ from the point $(x, f(x))$ to the point $(y, f(y))$ of the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$: $$\mathopen{}\left\{\mathopen{}\left(t x + (1 - t) y,\ t f(x) + (1 - t) f(y)\right)\mathclose{} : t \in [0, 1]\right\}\mathclose{}.$$ Above the point $t x + (1 - t) y$, the chord has height $t f(x) + (1 - t) f(y)$.

> **NOTE:**
>
> **Example 2 (A chord of** $x^2$) For $f(x) = x^2$, $x = -1$ and $y = 3$, the chord runs from $(-1, f(-1)) = (-1, 1)$ to $(3, f(3)) = (3, 9)$. With $t = \tfrac{1}{2}$, it passes through $\mathopen{}\left(\tfrac{1}{2} \cdot (-1) + \tfrac{1}{2} \cdot 3,\ \tfrac{1}{2} \cdot 1 + \tfrac{1}{2} \cdot 9\right)\mathclose{} = (1, 5)$, so above the point $1$ it has height $5$.

> **NOTE:**
>
> **Definition 3 (Convex function)** Let $f : \mathbb{R}^p \to \mathbb{R}$ be a [function](https://morrison-lab.github.io/mcs/functions.html#def-function). $f$ is **convex** [\[3\]](#ref-wikipedia_convex_function) if $$f(t x + (1 - t) y) \le t f(x) + (1 - t) f(y)$$ for all $x, y \in \mathbb{R}^p$ and all $t \in [0, 1]$.

> **NOTE:**
>
> *Remark 1* (Chords lie on or above the graph). The point $t x + (1 - t) y$ lies on the [line segment](#def-line-segment) from $x$ to $y$, and the right-hand side is the height above that point of the [chord](#def-chord) of $f$ from $x$ to $y$. So $f$ is [convex](#def-convex-function) when every chord lies on or above the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph).
>
> For example, take $f(x) = x^2$, $x = -1$, $y = 3$, and $t = \tfrac{1}{2}$. The point is $\tfrac{1}{2} \cdot (-1) + \tfrac{1}{2} \cdot 3 = 1$, where the graph has height $f(1) = 1$ and the chord has height
>
> $$\begin{aligned}
> \tfrac{1}{2} f(-1) + \tfrac{1}{2} f(3) &= \tfrac{1}{2} \cdot 1 + \tfrac{1}{2} \cdot 9 \\
> &= 5.
> \end{aligned}$$
>
> The chord is above the graph: $1 \le 5$.

> **NOTE:**
>
> **Definition 4 (Strictly convex function)** A function $f : \mathbb{R}^p \to \mathbb{R}$ is **strictly convex** if $f(t \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ (1 - t) \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) < t f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + (1 - t) f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$ [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ in $\mathbb{R}^p$ and all $t \in (0, 1)$.

> **NOTE:**
>
> **Definition 5 (Concave function)** A function $f : \mathbb{R}^p \to \mathbb{R}$ is **concave** if $-f$ is [convex](#def-convex-function).

> **NOTE:**
>
> **Definition 6 (Strictly concave function)** A function $f : \mathbb{R}^p \to \mathbb{R}$ is **strictly concave** if $-f$ is [strictly convex](#def-strictly-convex).

> **NOTE:**
>
> **Example 3 (Strictly convex, and convex but not strictly)**
>
> - $f(x) = x^2$ is [strictly convex](#def-strictly-convex):
>
>   $$\begin{aligned}
>   t x^2 + (1 - t) y^2 - (t x + (1 - t) y)^2
>   &= t x^2 + (1 - t) y^2 - t^2 x^2 - 2 t (1 - t) x y - (1 - t)^2 y^2
>   && \text{(expand the square)}
>   \\
>   &= t (1 - t) x^2 - 2 t (1 - t) x y + t (1 - t) y^2
>   && \text{(} t - t^2 = t (1 - t) \text{, } (1 - t) - (1 - t)^2 = t (1 - t) \text{)}
>   \\
>   &= t (1 - t) (x - y)^2,
>   && \text{(factor)}
>   \end{aligned}
>   \tag{1}$$
>
>   which is positive when $x \ne y$ and $t \in (0, 1)$. At $t \in \mathopen{}\left\{0, 1\right\}\mathclose{}$ or $x = y$ it is $0$, so $x^2$ is also [convex](#def-convex-function).
>
> - $f(x) = 2x + 1$ is convex but not strictly convex:
>
>   $$\begin{aligned}
>   f(t x + (1 - t) y) &= 2 t x + 2 (1 - t) y + 1 \\
>   &= t f(x) + (1 - t) f(y)
>   \end{aligned}
>   \tag{2}$$
>
>   for every $x, y, t$, so the [inequality](https://morrison-lab.github.io/mcs/proof-writing.html#def-inequality) holds, but never strictly. It is also [concave](#def-concave).

> **NOTE:**
>
> **Example 4 (Braking distances predicted from speeds)** The [`cars`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/cars.html) data in R give the speeds and stopping distances of 50 cars in the 1920s. Let $n$ be this number of cars. Let $s_{i}$ be the speed of car $i$ in miles per hour, and let $d_{i}$ be its stopping distance in feet.
>
> Predict each distance by $b s_{i}$, for one number $b$ that all the cars share. Subtract each prediction from the distance. Let $f(b)$ be the [sum](algebra-sums.llms.md#def-summation) of the [squares](algebra-basics.llms.md#def-square) of these differences:
>
> $$\begin{aligned}
> f(b)
> &= \sum_{i=1}^n{\mathopen{}\left(d_{i} - b s_{i}\right)\mathclose{}}^2 \\
> &\qquad \text{(definition)}
> \\
> &= \sum_{i=1}^nd_{i}^2 - 2 b \sum_{i=1}^ns_{i} d_{i} + b^2 \sum_{i=1}^ns_{i}^2 \\
> &\qquad \text{(expand)}
> \\
> &= 124{,}903 - 76{,}964 b + 13{,}228 b^2 \\
> &\qquad \text{(the data)}
> \end{aligned}
> \tag{3}$$
>
> The function $f$ is [strictly convex](#def-strictly-convex). To check, compare the [chord](#def-chord) of $f$ from $x$ to $y$ with the [graph](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) of $f$. As in [Equation 2](#eq-affine-not-strictly-convex), the first two terms add the same height to the chord as to the graph. Only the $b^2$ term leaves a difference. By [Equation 1](#eq-strictly-convex-square), that difference is
>
> $$\begin{aligned}
> &t f(x) + (1 - t) f(y) - f(t x + (1 - t) y) \\
> &\quad = 13{,}228 \, t (1 - t) (x - y)^2,
> \end{aligned}
> \tag{4}$$
>
> which is positive when $x \ne y$ and $t \in (0, 1)$.
>
> [Figure 1](#fig-convex-braking) draws the chord from $b = 1$ to $b = 5$. Halfway along, at $b = 3$, the chord has height 65,975 square feet, and the graph has height 13,063 square feet. The difference is 52,912 square feet, as [Equation 4](#eq-convex-braking-gap) gives with $t = \frac{1}{2}$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > multipliers <- seq(0, 6, by = 0.05)
> > squared_sums <- datasets::cars |>
> >   tibble::as_tibble() |>
> >   tidyr::expand_grid(multiplier = multipliers) |>
> >   dplyr::mutate(square = (dist - multiplier * speed)^2 / 1000) |>
> >   dplyr::summarize(total = sum(square), .by = multiplier)
> > chord_ends <- squared_sums |>
> >   dplyr::filter(dplyr::near(multiplier, 1) | dplyr::near(multiplier, 5))
> > lowest_total <- squared_sums |>
> >   dplyr::filter(dplyr::near(multiplier, 3)) |>
> >   dplyr::pull(total)
> > chord_middle <- mean(chord_ends$total)
> > multiplier_label <- "Multiplier, b (feet per mile per hour)"
> > total_label <- "Sum of squares, f (1000 square feet)"
> >
> > squared_sums |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = multiplier, y = total) +
> >   ggplot2::geom_line(linewidth = 1) +
> >   ggplot2::geom_line(
> >     data = chord_ends,
> >     colour = "#0072B2",
> >     linewidth = 1
> >   ) +
> >   ggplot2::annotate(
> >     "segment",
> >     x = 3,
> >     xend = 3,
> >     y = lowest_total,
> >     yend = chord_middle,
> >     colour = "firebrick",
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_point(
> >     data = chord_ends,
> >     colour = "#0072B2",
> >     size = 2.5
> >   ) +
> >   ggplot2::xlab(multiplier_label) +
> >   ggplot2::ylab(total_label)
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > # the speeds and stopping distances in R's cars data
> > speed = [
> >     4, 4, 7, 7, 8, 9, 10, 10, 10, 11, 11, 12, 12, 12, 12, 13, 13,
> >     13, 13, 14, 14, 14, 14, 15, 15, 15, 16, 16, 17, 17, 17, 18, 18,
> >     18, 18, 19, 19, 19, 20, 20, 20, 20, 20, 22, 23, 24, 24, 24, 24, 25,
> > ]
> > distance = [
> >     2, 10, 4, 22, 16, 10, 18, 26, 34, 17, 28, 14, 20, 24, 28, 26, 34,
> >     34, 46, 26, 36, 60, 80, 20, 26, 54, 32, 40, 32, 40, 50, 42, 56,
> >     76, 84, 36, 46, 68, 32, 48, 52, 56, 64, 66, 54, 70, 92, 93, 120, 85,
> > ]
> >
> >
> > def sum_of_squares(b):
> >     pairs = zip(speed, distance, strict=True)
> >     squares = [(d - b * s) ** 2 for s, d in pairs]
> >     return sum(squares) / 1000
> >
> >
> > multipliers = [step / 20 for step in range(121)]
> > totals = [sum_of_squares(b) for b in multipliers]
> > ends = [1, 5]
> > end_totals = [sum_of_squares(b) for b in ends]
> > chord_middle = sum(end_totals) / 2
> > lowest = sum_of_squares(3)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.8), layout="constrained")
> > curve = ax.plot(multipliers, totals, color="black", linewidth=2)
> > chord = ax.plot(
> >     ends, end_totals,
> >     color="#0072B2", linewidth=2, marker="o",
> > )
> > gap = ax.plot(
> >     [3, 3], [lowest, chord_middle],
> >     color="firebrick", linestyle="dashed",
> > )
> > ax.set_xlabel("Multiplier, b (feet per mile per hour)")
> > ax.set_ylabel("Sum of squares, f (1000 square feet)")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![A U-shaped curve of the sum of squares against the multiplier b, from 0 to 6. The curve is lowest near b = 3. A blue line joins the points of the curve at b = 1 and b = 5, and it lies over the curve between them. A dashed red vertical segment at b = 3 runs from the curve up to the blue line.](algebra-convexity_files/figure-html/convex-braking-r-1.png)](algebra-convexity_files/figure-html/convex-braking-r-1.png "Figure 1: The sum of squares f(b) (black) with its chord from b = 1 to b = 5 (blue).  The dashed segment is the difference between the chord and the graph at b = 3.")
> >
> > ## Python
> >
> > [![A U-shaped curve of the sum of squares against the multiplier b, from 0 to 6. The curve is lowest near b = 3. A blue line joins the points of the curve at b = 1 and b = 5, and it lies over the curve between them. A dashed red vertical segment at b = 3 runs from the curve up to the blue line.](algebra-convexity_files/figure-html/convex-braking-python-1.png)](algebra-convexity_files/figure-html/convex-braking-python-1.png "Figure 1: The sum of squares f(b) (black) with its chord from b = 1 to b = 5 (blue).  The dashed segment is the difference between the chord and the graph at b = 3.")
> >
> > Figure 1: The [sum](algebra-sums.llms.md#def-summation) of [squares](algebra-basics.llms.md#def-square) $f(b)$ (black) with its [chord](#def-chord) from $b = 1$ to $b = 5$ (blue). The dashed segment is the difference between the chord and the [graph](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) at $b = 3$.

> **NOTE:**
>
> *Remark 2* (Which way a convex function bends). Every [chord](#def-chord) lies on or above the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of a [convex function](#def-convex-function), so the graph opens upward, like the graph of $x^2$ in [Remark 1](#rem-convex-chord-above-graph). Calculus courses call such a function “concave up”, and call a [concave function](#def-concave) “concave down” [\[3\]](#ref-wikipedia_convex_function). Some other texts call a convex function “convex down” and a concave function “convex up” [\[3\]](#ref-wikipedia_convex_function). So in those texts “convex up” describes a graph that opens downward, like the graph of $-x^2$.

> **NOTE:**
>
> *Remark 3* (Which way a concave function bends). The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of a [concave function](#def-concave) opens downward, like the graph of $-x^2$, because the graph of a [convex function](#def-convex-function) opens upward. Calculus courses call a concave function “concave down” [\[3\]](#ref-wikipedia_convex_function), and some other texts call it “convex up” [\[3\]](#ref-wikipedia_convex_function).

> **NOTE:**
>
> **Example 5 (A function that is not convex)** The function in [Exercise 5 in Equalities, Inequalities and Minimizers](algebra-basics.llms.md#exr-local-vs-global-min), $f(x) = x^3 - 3x$, is not convex. Take $x = -2$, $y = 0$, $t = \tfrac{1}{2}$. The point is $\tfrac{1}{2} \cdot (-2) + \tfrac{1}{2} \cdot 0 = -1$, where the graph has height
>
> $$\begin{aligned}
> f(-1) &= -1 + 3 \\
> &= 2,
> \end{aligned}$$
>
> but the chord has height
>
> $$\begin{aligned}
> \tfrac{1}{2} f(-2) + \tfrac{1}{2} f(0) &= \tfrac{1}{2} (-8 + 6) + \tfrac{1}{2} \cdot 0 \\
> &= -1,
> \end{aligned}$$
>
> and $2 \le -1$ is false.

> **NOTE:**
>
> **Example 6 (A convex and a non-convex function)** $f(x) = (x - 2)^2$ is convex ([Definition 3](#def-convex-function)): by expanding the square, $f(t x + (1 - t) y) - t f(x) - (1 - t) f(y) = -t (1 - t) (x - y)^2 \le 0$. Its local minimizer $x^* = 2$ is also a global minimizer, since
>
> $$\begin{aligned}
> f(x) &= (x - 2)^2 \\
> &\ge 0 \\
> &= f(2)
> \end{aligned}$$
>
> for every $x$.
>
> Without convexity, a local minimizer need not be global: $f(x) = x^3 - 3x$ is not convex ([Example 5](#exm-cubic-not-convex)), and it has a local minimizer at $x^* = 1$ that is not global ([Exercise 5 in Equalities, Inequalities and Minimizers](algebra-basics.llms.md#exr-local-vs-global-min)).

> **NOTE:**
>
> **Theorem 1 (Local minimizers of convex functions are global)** Let $f : \mathbb{R}^p \to \mathbb{R}$ be a [convex function](#def-convex-function). Every [local minimizer](algebra-basics.llms.md#def-local-minimizer) of $f$ is a [global minimizer](algebra-basics.llms.md#def-global-minimizer) of $f$ over $\mathbb{R}^p$.

> **NOTE:**
>
> *Proof*. Let $x^*$ be a local minimizer of $f$, so there is a $\delta> 0$ with $f(x^*) \le f(x)$ whenever $\mathopen{}\left\lVert x - x^*\right\rVert\mathclose{} < \delta$ ([Definition 21 in Equalities, Inequalities and Minimizers](algebra-basics.llms.md#def-local-minimizer)). Suppose $x^*$ is not a global minimizer ([Definition 20 in Equalities, Inequalities and Minimizers](algebra-basics.llms.md#def-global-minimizer)). Then some $y \in \mathbb{R}^p$ has $f(y) < f(x^*)$, and in particular $y \ne x^*$.
>
> Let $t = \min{\mathopen{}\left\{\tfrac{1}{2}, \dfrac{\delta}{2 \mathopen{}\left\lVert y - x^*\right\rVert\mathclose{}}\right\}\mathclose{}}$, so $t \in (0, 1)$, and let $z = t y + (1 - t) x^*$. Then $z - x^* = t (y - x^*)$, so $\mathopen{}\left\lVert z - x^*\right\rVert\mathclose{} = t \mathopen{}\left\lVert y - x^*\right\rVert\mathclose{} \le \delta/ 2 < \delta$.
>
> By convexity, $$f(z) \le t f(y) + (1 - t) f(x^*) < t f(x^*) + (1 - t) f(x^*) = f(x^*),$$ where the strict inequality uses $t > 0$ and $f(y) < f(x^*)$. So $f(z) < f(x^*)$ with $\mathopen{}\left\lVert z - x^*\right\rVert\mathclose{} < \delta$, which contradicts $x^*$ being a local minimizer. Hence $x^*$ is a global minimizer.

> **NOTE:**
>
> **Theorem 2 (Jensen’s inequality for a weighted average)** Let $f : \mathbb{R}^p \to \mathbb{R}$ be a [convex function](#def-convex-function) [\[4\]](#ref-wikipedia_jensens_inequality). Let $x_1, \ldots, x_n \in \mathbb{R}^p$, and let $w_1, \ldots, w_n \ge 0$ be weights with $\sum_{i=1}^nw_i = 1$. Then $$f\mathopen{}\left(\sum_{i=1}^nw_i x_i\right)\mathclose{} \le \sum_{i=1}^nw_i f(x_i).$$

> **NOTE:**
>
> *Proof*. The proof is by induction on $n$.
>
> For $n = 1$ the weight is $w_1 = 1$, and both sides equal $f(x_1)$.
>
> Now let $n \ge 2$, and assume the inequality holds for $n - 1$ points. If $w_n = 1$, the other weights are all $0$, and both sides equal $f(x_n)$. Otherwise let
>
> $$\begin{aligned}
> s &= 1 - w_n \\
> &= \sum_{i=1}^{n-1} w_i \\
> &> 0
> \end{aligned}$$
>
> and $$y = \sum_{i=1}^{n-1} \frac{w_i}{s} x_i.$$ The weights $w_i / s$ are non-negative and sum to $1$, so the induction assumption gives $$f(y) \le \sum_{i=1}^{n-1} \frac{w_i}{s} f(x_i).$$ Since $\sum_{i=1}^nw_i x_i = s y + (1 - s) x_n$ and $s \in (0, 1]$, the definition of a convex function ([Definition 3](#def-convex-function)) gives $$f\mathopen{}\left(\sum_{i=1}^nw_i x_i\right)\mathclose{}
> = f(s y + (1 - s) x_n)
> \le s f(y) + (1 - s) f(x_n).$$ Substituting the bound on $f(y)$, and using $1 - s = w_n$, $$s f(y) + (1 - s) f(x_n)
> \le \sum_{i=1}^{n-1} w_i f(x_i) + w_n f(x_n)
> = \sum_{i=1}^nw_i f(x_i).$$

> **NOTE:**
>
> **Example 7 (The average of the squares is at least the square of the average)** Take $f(x) = x^2$. It is convex by [Definition 3](#def-convex-function): for $t \in [0, 1]$, $$t x^2 + (1 - t) y^2 - \mathopen{}\left(t x + (1 - t) y\right)\mathclose{}^2 = t (1 - t) (x - y)^2 \ge 0.$$ Take the three points $x_1 = 1$, $x_2 = 2$, $x_3 = 6$, and the equal weights
>
> $$\begin{aligned}
> w_1 &= w_2 \\
> &= w_3 \\
> &= \tfrac{1}{3}.
> \end{aligned}$$
>
> The weighted average of the points is their ordinary average, $\tfrac{1}{3}(1 + 2 + 6) = 3$, so the left side of [Theorem 2](#thm-jensen) is $f(3) = 9$. The right side is the average of the squares, $\tfrac{1}{3}(1 + 4 + 36) = \tfrac{41}{3}$. The inequality holds: $9 \le \tfrac{41}{3}$.
>
> The gap is $\tfrac{41}{3} - 9 = \tfrac{14}{3}$. That is the average squared distance of the points from their average, $\tfrac{1}{3}\mathopen{}\left((1-3)^2 + (2-3)^2 + (6-3)^2\right)\mathclose{} = \tfrac{14}{3}$, which statistics calls the variance of the three points (about their [mean](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-mean), defined later). For $f(x) = x^2$, Jensen’s inequality says this average squared distance is never negative.

> **NOTE:**
>
> *Remark 4* (The inequality reverses for concave functions). If $f$ is [concave](#def-concave), then $-f$ is convex, and applying [Theorem 2](#thm-jensen) to $-f$ reverses the inequality: $f\mathopen{}\left(\sum_i w_i x_i\right)\mathclose{} \ge \sum_i w_i f(x_i)$. For $f(x) = -x^2$ and the points in [Example 7](#exm-jensen), $f(3) = -9 \ge -\tfrac{41}{3}$.

# 2 Infimum and supremum

mcs defines an [upper bound and a lower bound](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-bound) of a [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). On this page, we denote an upper bound by $u$ and a lower bound by $\ell$.

> **NOTE:**
>
> **Definition 7 (Bounded above)** A [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) is **bounded above** if it has an [upper bound](#def-upper-bound) [\[5\]](#ref-wiktionary_bounded), [\[6\]](#ref-wiktionary_above). A [real-valued function](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-vector-valued) is bounded above if its [image](https://morrison-lab.github.io/mcs/functions.html#def-image) is.

> **NOTE:**
>
> **Definition 8 (Bounded below)** A [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set) of [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) is **bounded below** if it has a [lower bound](#def-lower-bound) [\[5\]](#ref-wiktionary_bounded), [\[7\]](#ref-wiktionary_below). A [real-valued function](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-vector-valued) is bounded below if its [image](https://morrison-lab.github.io/mcs/functions.html#def-image) is.

> **NOTE:**
>
> **Definition 9 (Bounded)** A set $A \subseteq \mathbb{R}$ is **bounded** if it is both bounded above ([Definition 7](#def-bounded-above)) and bounded below ([Definition 8](#def-bounded-below)). A [real-valued function](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-vector-valued) is bounded if its [image](https://morrison-lab.github.io/mcs/functions.html#def-image) is.

> **NOTE:**
>
> **Example 8 (Bounded and unbounded sets)**
>
> - For $A = (0, 1]$, $1$, $2$, and $100$ are upper bounds, and $0$ and $-5$ are lower bounds, so $A$ is bounded. $0.5$ is not an upper bound, because $0.6 \in A$ and $0.6 > 0.5$.
> - The natural numbers $\mathbb{N}= \mathopen{}\left\{1, 2, 3, \ldots\right\}\mathclose{}$ are bounded below, by $1$, but not bounded above: for any real number $u$, some natural number $n$ satisfies $n > u$.

> **NOTE:**
>
> **Theorem 3 (Completeness of the real numbers)** Let $A \subseteq \mathbb{R}$ be nonempty [\[8\]](#ref-wikipedia_least_upper_bound_property).
>
> - If $A$ is [bounded above](#def-bounded-above), the set of upper bounds of $A$ has a [minimum](algebra-basics.llms.md#def-minimum).
> - If $A$ is bounded below, the set of lower bounds of $A$ has a [maximum](algebra-basics.llms.md#def-maximum).

> **NOTE:**
>
> *Proof*. The first statement is the least-upper-bound property of $\mathbb{R}$ [\[9\]](#ref-rudin1976principles), Definition 1.8, p. 4, and Theorem 1.19, p. 8. For the second, let $-A = \mathopen{}\left\{-a : a \in A\right\}\mathclose{}$. Negating both sides of an inequality reverses it ([Theorem 6 in Equalities, Inequalities and Minimizers](algebra-basics.llms.md#thm-neg-ineq)), so $\ell$ is a lower bound of $A$ exactly when $-\ell$ is an upper bound of $-A$. The set $-A$ is nonempty and bounded above, so by the first statement its upper bounds have a minimum $u$, and then $-u$ is the largest lower bound of $A$.

> **NOTE:**
>
> **Example 9 (Completeness for an interval)** For $A = (1, 2]$, the lower bounds of $A$ are the numbers $\ell\le 1$, and the largest of them is $1$. The upper bounds of $A$ are the numbers $u\ge 2$, and the smallest of them is $2$.

> **NOTE:**
>
> **Definition 10 (Infimum, greatest lower bound)** Let $A \subseteq \mathbb{R}$ be nonempty and bounded below ([Definition 8](#def-bounded-below)). The **infimum** of $A$ [\[10\]](#ref-wikipedia_infimum_and_supremum), written $\inf A$, is the greatest real number $t$ satisfying $t \le a$ for all $a \in A$:
>
> $$\inf A \stackrel{\text{def}}{=}\max\mathopen{}\left\{t \in \mathbb{R}: \forall a \in A,\ t \le a\right\}\mathclose{}$$
>
> If $A$ is nonempty but not bounded below, we write $\inf A = -\infty$ by convention.

> **NOTE:**
>
> *Remark 5* (Existence of the infimum, and when it is a minimum). The maximum in [Definition 10](#def-infimum) always exists, by the completeness of the real numbers ([Theorem 3](#thm-completeness)). For example, for $A = (1, 2]$, the numbers $t$ with $t \le a$ for all $a \in A$ are those with $t \le 1$, and the largest of them is $1$, so $\inf A = 1$.
>
> If the infimum belongs to $A$, it equals the minimum: $\inf A = \min A$. For example,
>
> $$\begin{aligned}
> \inf [1, 2] &= 1 \\
> &= \min [1, 2].
> \end{aligned}$$
>
> For $A = (1, 2]$, the infimum $1$ is not in $A$, and $A$ has no minimum.

> **NOTE:**
>
> **Example 10 (Numerical examples of infimum)**
>
> - $\inf\{1, 2, 3\} = 1$, since $1$ is the smallest element.
>
> - $$\begin{aligned}
>   \inf(0.5, 1] &= 0.5 \\
>   &= \min[0.5, 1]:
>   \end{aligned}$$
>
>   for intervals open below, the infimum equals the minimum of the corresponding closed-below interval, even though $0.5 \notin (0.5, 1]$. More generally,
>
>   $$\begin{aligned}
>   \inf(c, b] &= \min[c, b] \\
>   &= c
>   \end{aligned}$$
>
>   for any $c < b$.
>
> - $\inf\{t \ge 0 : t > 0.5\} = 0.5$, even though $0.5$ itself is not in the set.
>
> - $\inf\{-1, -2, -3, \ldots\} = -\infty$, because no real number is less than or equal to every element of that set.

> **NOTE:**
>
> **Definition 11 (Supremum, least upper bound)** Let $A \subseteq \mathbb{R}$ be nonempty and bounded above ([Definition 7](#def-bounded-above)). The **supremum** of $A$ [\[10\]](#ref-wikipedia_infimum_and_supremum), written $\sup A$, is the smallest real number $t$ satisfying $a \le t$ for all $a \in A$:
>
> $$\sup A \stackrel{\text{def}}{=}\min\mathopen{}\left\{t \in \mathbb{R}: \forall a \in A,\ a \le t\right\}\mathclose{}$$
>
> If $A$ is nonempty but not bounded above, we write $\sup A = +\infty$ by convention.

> **NOTE:**
>
> *Remark 6* (Existence of the supremum, and when it is a maximum). The minimum in [Definition 11](#def-supremum) always exists, by the completeness of the real numbers ([Theorem 3](#thm-completeness)). For example, for $A = [1, 2)$, the numbers $t$ with $a \le t$ for all $a \in A$ are those with $t \ge 2$, and the smallest of them is $2$, so $\sup A = 2$.
>
> If the supremum belongs to $A$, it equals the maximum: $\sup A = \max A$. For example,
>
> $$\begin{aligned}
> \sup [1, 2] &= 2 \\
> &= \max [1, 2].
> \end{aligned}$$
>
> For $A = [1, 2)$, the supremum $2$ is not in $A$, and $A$ has no maximum.

> **NOTE:**
>
> **Example 11 (Numerical examples of supremum)**
>
> - $\sup\{1, 2, 3\} = 3$, since $3$ is the largest element.
> - $\sup\{t \ge 0 : t < 0.5\} = 0.5$, even though $0.5$ itself is not in the set.
> - $\sup\{1, 2, 3, \ldots\} = +\infty$, because no real number is greater than or equal to every element of that set.

# Definitions on this page

- [Definition 1 (Line segment)](#def-line-segment)
- [Definition 2 (Chord)](#def-chord)
- [Definition 3 (Convex function)](#def-convex-function)
- [Definition 4 (Strictly convex function)](#def-strictly-convex)
- [Definition 5 (Concave function)](#def-concave)
- [Definition 6 (Strictly concave function)](#def-strictly-concave)
- [Definition 7 (Bounded above)](#def-bounded-above)
- [Definition 8 (Bounded below)](#def-bounded-below)
- [Definition 9 (Bounded)](#def-bounded)
- [Definition 10 (Infimum, greatest lower bound)](#def-infimum)
- [Definition 11 (Supremum, least upper bound)](#def-supremum)

Back to top

## References

\[1\]

Wikipedia contributors, “Line segment — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Line_segment>

\[2\]

Wikipedia contributors, “Chord (geometry) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Chord_(geometry)>

\[3\]

Wikipedia contributors, “Convex function — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Convex_function>

\[4\]

Wikipedia contributors, “Jensen’s inequality — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Jensen%27s_inequality>

\[5\]

Wiktionary contributors, “Bounded — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/bounded>

\[6\]

Wiktionary contributors, “Above — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/above>

\[7\]

Wiktionary contributors, “Below — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/below>

\[8\]

Wikipedia contributors, “Least-upper-bound property — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Least-upper-bound_property>

\[9\]

W. Rudin, *Principles of mathematical analysis*, 3rd ed. in International series in pure and applied mathematics. New York: McGraw-Hill, 1976.

\[10\]

Wikipedia contributors, “Infimum and supremum — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Infimum_and_supremum>
