# Exponential Growth and Decay

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-31 08:10:15 (PST)

# 1 Two shapes of exponential change

A quantity that grows or shrinks at a [rate](algebra-sums.llms.md#def-rate) [proportional](algebra-sums.llms.md#def-proportional) to its own size follows an exponential curve, and its [rate of change](calculus-derivatives.llms.md#def-derivative) is a constant multiple of the quantity itself.

> **NOTE:**
>
> **Definition 1 (Exponential growth)** A quantity $f(t)$ that depends on time $t$ shows **exponential growth** [\[1\]](#ref-wikipedia_exponential_growth) when there are constants $A > 0$ and $k > 0$ such that, for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$,
>
> $$f(t) = A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}},
> \tag{1}$$
>
> where $\operatorname{exp}$ is the [exponential function](algebra-exponentials.llms.md#def-exponential-function). Here $A = f(0)$ is the starting amount, and a larger $k$ makes $f$ grow faster. [Figure 1](#fig-exponential-growth) [graphs](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) one such quantity.
>
> Show code
>
> ``` downlit
> growth_time <- seq(0, 6, length.out = 121)
> growth_value <- exp(growth_time / 2)
> growth_curve <- tibble::tibble(time = growth_time, value = growth_value) |>
>   labelled::set_variable_labels(time = "Time, t", value = "f(t)")
> growth_curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = time, y = value) +
>   ggplot2::geom_line()
> ```
>
> > **NOTE:**
> >
> > [![A curve over t from 0 to 6 that starts at height 1 at t = 0, rises slowly at first and then ever more steeply, reaching about 20 at t = 6.](calculus-exponential-growth_files/figure-html/fig-exponential-growth-1.png)](calculus-exponential-growth_files/figure-html/fig-exponential-growth-1.png "Figure 1: Exponential growth with A = 1 and k = 1/2")
> >
> > Figure 1: Exponential growth with $A = 1$ and $k = 1/2$

> **NOTE:**
>
> **Example 1 (The population of the United States from 1790 to 1860)** Every ten years since 1790, a census has counted the people of the United States. The [`uspop`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/uspop.html) data in R hold the counts, in millions of people. Let $f(t)$ be the population $t$ decades after 1790. The counts of 1790 and 1860 are $f(0) = 3.93$ and $f(7) = 31.4$.
>
> The [exponential growth](#def-exponential-growth) curve through these two counts has $A = 3.93$, and its $k$ solves
>
> $$\begin{aligned}
> 31.4
> &= 3.93 \cdot{\operatorname{exp}\mathopen{}\left\{7 k\right\}\mathclose{}}
> && \text{(substitute } A \text{ and } t = 7 \text{)}
> \\
> k
> &= \frac{1}{7} {\operatorname{log}\mathopen{}\left\{\frac{31.4}{3.93}\right\}\mathclose{}}
> && \text{(solve for } k \text{)}
> \\
> &\approx 0.297.
> && \text{(per decade)}
> \end{aligned}
> \tag{2}$$
>
> [Figure 2](#fig-us-population) shows the curve and the counts. Up to 1860, the curve is within 2% of every count. Over those seventy years, the population grew by a factor of about ${\operatorname{exp}\mathopen{}\left\{k\right\}\mathclose{}} \approx 1.35$ in every decade.
>
> The counts after 1860 fall below the curve. In 1900 the curve gives 103 million people, and the census counted 76 million. Exponential growth describes this population well only up to 1860.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > census_decade <- 0:11
> > census_count <- as.numeric(datasets::uspop)[census_decade + 1]
> > census <- tibble::tibble(decade = census_decade, people = census_count)
> >
> > # the curve passes through the counts of 1790 and 1860
> > start <- census_count[1]
> > rate <- log(census_count[8] / start) / 7
> > curve_decade <- seq(0, 11, by = 0.1)
> > curve_people <- start * exp(rate * curve_decade)
> > curve <- tibble::tibble(decade = curve_decade, people = curve_people) |>
> >   labelled::set_variable_labels(
> >     decade = "Decades since 1790, t",
> >     people = "Population (millions), f(t)"
> >   )
> >
> > curve |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = decade, y = people) +
> >   ggplot2::geom_line(colour = "#0072B2") +
> >   ggplot2::geom_point(data = census, colour = "#D55E00", size = 2) +
> >   ggplot2::expand_limits(y = 0)
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > # the counts of R's uspop data, in millions of people
> > census_count = np.array([
> >     3.93, 5.31, 7.24, 9.64, 12.9, 17.1,
> >     23.2, 31.4, 39.8, 50.2, 62.9, 76.0,
> > ])
> > census_decade = np.arange(12)
> >
> > # the curve passes through the counts of 1790 and 1860
> > start = census_count[0]
> > rate = np.log(census_count[7] / start) / 7
> > curve_decade = np.linspace(0, 11, 111)
> > curve_people = start * np.exp(rate * curve_decade)
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > ax.plot(curve_decade, curve_people, color="#0072B2")
> > ax.plot(census_decade, census_count, "o", color="#D55E00")
> > ax.set_xlabel("Decades since 1790, t")
> > ax.set_ylabel("Population (millions), f(t)")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Twelve dots show the census counts from 1790 to 1900, rising from about 4 to 76 million people. A rising curve passes through or next to the first eight dots. After decade 7 it climbs above the dots and ends near 103 million.](calculus-exponential-growth_files/figure-html/us-population-r-1.png)](calculus-exponential-growth_files/figure-html/us-population-r-1.png "Figure 2: The census counts of the United States population from 1790 to 1900 (dots), and the exponential growth curve through the counts of 1790 and 1860.")
> >
> > ## Python
> >
> > [![Twelve dots show the census counts from 1790 to 1900, rising from about 4 to 76 million people. A rising curve passes through or next to the first eight dots. After decade 7 it climbs above the dots and ends near 103 million.](calculus-exponential-growth_files/figure-html/us-population-python-1.png)](calculus-exponential-growth_files/figure-html/us-population-python-1.png "Figure 2: The census counts of the United States population from 1790 to 1900 (dots), and the exponential growth curve through the counts of 1790 and 1860.")
> >
> > Figure 2: The census counts of the United States population from 1790 to 1900 (dots), and the [exponential growth](#def-exponential-growth) curve through the counts of 1790 and 1860.

> **NOTE:**
>
> **Definition 2 (Exponential decay)** A quantity $f(t)$ that depends on time $t$ shows **exponential decay** [\[2\]](#ref-wikipedia_exponential_decay) when there are constants $A > 0$ and $k < 0$ such that, for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$,
>
> $$f(t) = A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}.
> \tag{3}$$
>
> The [formula](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-closed-form-expression) in [Equation 3](#eq-exponential-decay) is that of [exponential growth](#def-exponential-growth) with a negative $k$, so $f$ shrinks toward 0 instead of growing. [Figure 3](#fig-exponential-decay) [graphs](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) one such quantity.
>
> Show code
>
> ``` downlit
> decay_time <- seq(0, 6, length.out = 121)
> decay_value <- exp(-decay_time / 2)
> decay_curve <- tibble::tibble(time = decay_time, value = decay_value) |>
>   labelled::set_variable_labels(time = "Time, t", value = "f(t)")
> decay_curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = time, y = value) +
>   ggplot2::geom_line()
> ```
>
> > **NOTE:**
> >
> > [![A curve over t from 0 to 6 that starts at height 1 at t = 0, falls steeply at first and then ever more slowly, reaching about 0.05 at t = 6.](calculus-exponential-growth_files/figure-html/fig-exponential-decay-1.png)](calculus-exponential-growth_files/figure-html/fig-exponential-decay-1.png "Figure 3: Exponential decay with A = 1 and k = -1/2")
> >
> > Figure 3: Exponential decay with $A = 1$ and $k = -1/2$

# 2 Rates of growth and decay

> **NOTE:**
>
> **Theorem 1 (The derivative of** $A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$ is $k$ times $A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$) If $A$ and $k$ are constants, and $f(t) = A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$ for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$, as in [exponential growth](#def-exponential-growth) and [exponential decay](#def-exponential-decay), then the [derivative](calculus-derivatives.llms.md#def-derivative) of $f$ is $k$ times $f$:
>
> $$f'(t) = k f(t).
> \tag{4}$$

> **NOTE:**
>
> *Proof*. Write $f(t) = A {\operatorname{exp}\mathopen{}\left\{g(t)\right\}\mathclose{}}$ with [inner function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-inner-function) $g(t) = k t$, whose [derivative](calculus-derivatives.llms.md#def-derivative) is $g'(t) = k$. Then
>
> $$\begin{aligned}
> f'(t)
> &= A \cdot\mathopen{}\left({\operatorname{exp}\mathopen{}\left\{g(t)\right\}\mathclose{}}\right)\mathclose{}'
> && \text{(}\href{calculus-derivatives.html#thm-deriv-const-factor}{\text{Theorem~2 in Derivatives}}\text{)}
> \\
> &= A \cdot g'(t) {\operatorname{exp}\mathopen{}\left\{g(t)\right\}\mathclose{}}
> && \text{(}\href{calculus-derivatives.html#thm-chain-rule}{\text{Theorem~10 in Derivatives}}\text{ and }\href{calculus-derivatives.html#thm-deriv-exp}{\text{Theorem~5 in Derivatives}}\text{)}
> \\
> &= A \cdot k {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}
> && \text{(substitute } g(t) = k t \text{ and } g'(t) = k \text{)}
> \\
> &= k \cdot A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}
> && \text{(reorder the factors)}
> \\
> &= k f(t).
> && \text{(definition of } f \text{)}
> \end{aligned}
> \tag{5}$$

> **NOTE:**
>
> **Corollary 1 (Exponential growth and decay have a constant relative rate of change)** If $A$ is a positive constant ($A > 0$) and $k$ is a constant, and $f(t) = A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$ for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$, then the [logarithmic derivative](calculus-derivatives.llms.md#def-logarithmic-derivative) of $f$ is the constant $k$:
>
> $$\frac{f'(t)}{f(t)} = k.
> \tag{6}$$

> **NOTE:**
>
> *Proof*. By [Theorem 1](#thm-exponential-rate), $f'(t) = k f(t)$. The [exponential function](algebra-exponentials.llms.md#def-exponential-function) is positive, so ${\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}} > 0$; with $A > 0$, the product $f(t) = A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$ is positive too. Dividing both sides of $f'(t) = k f(t)$ by $f(t)$ gives $\frac{f'(t)}{f(t)} = k$.

# 3 Doubling time and half-life

> **NOTE:**
>
> **Definition 3 (Doubling time)** The **doubling time** of a quantity $f(t)$ with [exponential growth](#def-exponential-growth) [\[3\]](#ref-wikipedia_doubling_time) is the length of time $T > 0$ it takes $f$ to double from any starting time: for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$,
>
> $$f(t + T) = 2 f(t).
> \tag{7}$$

> **NOTE:**
>
> **Theorem 2 (Exponential growth doubles every** ${\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}} / k$ time units) If $A$ is a positive constant ($A > 0$) and $k$ is a positive constant ($k > 0$), and $f(t) = A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$ for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$, so that $f$ shows [exponential growth](#def-exponential-growth), then the [doubling time](#def-doubling-time) of $f$ is
>
> $$T = \frac{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}}{k}.
> \tag{8}$$

> **NOTE:**
>
> *Proof*. For every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$ and every $T$,
>
> $$\begin{aligned}
> f(t + T)
> &= A {\operatorname{exp}\mathopen{}\left\{k t + k T\right\}\mathclose{}}
> && \text{(definition of } f \text{)}
> \\
> &= A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}} \cdot{\operatorname{exp}\mathopen{}\left\{k T\right\}\mathclose{}}
> && \text{(exponential of a sum)}
> \\
> &= f(t) \cdot{\operatorname{exp}\mathopen{}\left\{k T\right\}\mathclose{}}.
> && \text{(definition of } f \text{)}
> \end{aligned}
> \tag{9}$$
>
> The middle step is [the exponential of a sum](algebra-exponentials.llms.md#thm-exp-sum). So $f(t + T) = 2 f(t)$ for every $t$ exactly when ${\operatorname{exp}\mathopen{}\left\{k T\right\}\mathclose{}} = 2$, since $f(t) > 0$. Taking the [natural logarithm](algebra-exponentials.llms.md#def-natural-log) of both sides gives $k T = {\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}$, since [the natural logarithm undoes the exponential](algebra-exponentials.llms.md#thm-exp-log-inverse). Dividing by $k > 0$ gives $T = \frac{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}}{k}$.

> **NOTE:**
>
> **Definition 4 (Half-life)** The **half-life** of a quantity $f(t)$ with [exponential decay](#def-exponential-decay) [\[4\]](#ref-wikipedia_half_life) is the length of time $T > 0$ it takes $f$ to fall to half its value from any starting time: for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$,
>
> $$f(t + T) = \frac{1}{2} f(t).
> \tag{10}$$

> **NOTE:**
>
> **Theorem 3 (Exponential decay with rate constant** $k$ has half-life ${\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}} / (-k)$) If $A$ is a positive constant ($A > 0$) and $k$ is a negative constant ($k < 0$), and $f(t) = A {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$ for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$, so that $f$ shows [exponential decay](#def-exponential-decay), then the [half-life](#def-half-life) of $f$ is
>
> $$T = \frac{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}}{-k}.
> \tag{11}$$

> **NOTE:**
>
> *Proof*. As in the proof of [Theorem 2](#thm-doubling-time), $f(t + T) = f(t) \cdot{\operatorname{exp}\mathopen{}\left\{k T\right\}\mathclose{}}$ for every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $t$ and every $T$. So $f(t + T) = \frac{1}{2} f(t)$ for every $t$ exactly when ${\operatorname{exp}\mathopen{}\left\{k T\right\}\mathclose{}} = \frac{1}{2}$, since $f(t) > 0$. Taking the [natural logarithm](algebra-exponentials.llms.md#def-natural-log) of both sides gives $k T = {\operatorname{log}\mathopen{}\left\{\frac{1}{2}\right\}\mathclose{}}$, since [the natural logarithm undoes the exponential](algebra-exponentials.llms.md#thm-exp-log-inverse), and ${\operatorname{log}\mathopen{}\left\{\frac{1}{2}\right\}\mathclose{}} = -{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}$, because [the logarithm of a reciprocal is the negative of the logarithm](algebra-exponentials.llms.md#cor-log-recip). Dividing $k T = -{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}$ by $k < 0$ gives $T = \frac{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}}{-k}$.

> **NOTE:**
>
> **Example 2 (The decay of carbon-14)** Carbon-14 has a [half-life](#def-half-life) of about 5700 years [\[5\]](#ref-wikipedia_carbon_14). Let $f(t)$ be the [fraction](algebra-sums.llms.md#def-fraction) of the carbon-14 in a sample that is left after $t$ years, so that $f(0) = 1$. Carbon-14 shows [exponential decay](#def-exponential-decay), so $f(t) = {\operatorname{exp}\mathopen{}\left\{k t\right\}\mathclose{}}$ for some $k < 0$, and by [Theorem 3](#thm-half-life)
>
> $$\begin{aligned}
> 5700
> &= \frac{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}}{-k}
> && \text{(}\href{#thm-half-life}{\text{Theorem~3}}\text{)}
> \\
> k
> &= -\frac{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}}{5700}
> && \text{(solve for } k \text{)}
> \\
> &\approx -0.0001216
> && \text{(per year)}
> \end{aligned}
> \tag{12}$$
>
> After 10000 years, the fraction left is
>
> $$\begin{aligned}
> f(10000)
> &= {\operatorname{exp}\mathopen{}\left\{-\frac{{\operatorname{log}\mathopen{}\left\{2\right\}\mathclose{}}}{5700} \cdot 10000\right\}\mathclose{}}
> && \text{(substitute } k \text{ and } t \text{)}
> \\
> &\approx {\operatorname{exp}\mathopen{}\left\{-1.216\right\}\mathclose{}}
> && \text{(multiply out the exponent)}
> \\
> &\approx 0.296,
> && \text{(evaluate)}
> \end{aligned}
> \tag{13}$$
>
> so a bit less than a third of the carbon-14 is left. By [Theorem 1](#thm-exponential-rate), the sample loses its carbon-14 at a [rate](algebra-sums.llms.md#def-rate) of $-k f(t)$, about 0.012% of what is left each year. [Figure 4](#fig-carbon-14) [graphs](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) $f$.
>
> Show code
>
> ``` downlit
> c14_rate <- -log(2) / 5700
> c14_time <- seq(0, 30000, length.out = 301)
> c14_value <- exp(c14_rate * c14_time)
> c14_curve <- tibble::tibble(time = c14_time, value = c14_value) |>
>   labelled::set_variable_labels(
>     time = "Years, t",
>     value = "Fraction left, f(t)"
>   )
> c14_mark_value <- exp(c14_rate * 10000)
> c14_mark <- tibble::tibble(time = 10000, value = c14_mark_value)
> c14_curve |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = time, y = value) +
>   ggplot2::geom_line() +
>   ggplot2::geom_point(data = c14_mark)
> ```
>
> > **NOTE:**
> >
> > [![A decreasing curve over t from 0 to 30000 years that starts at 1, passes 0.5 at 5700 years, about 0.3 at 10000 years, and about 0.026 at 30000 years. A point marks the value at 10000 years.](calculus-exponential-growth_files/figure-html/fig-carbon-14-1.png)](calculus-exponential-growth_files/figure-html/fig-carbon-14-1.png "Figure 4: Fraction of carbon-14 left after t years, with a half-life of 5700 years")
> >
> > Figure 4: Fraction of carbon-14 left after $t$ years, with a half-life of 5700 years

# Definitions on this page

- [Definition 1 (Exponential growth)](#def-exponential-growth)
- [Definition 2 (Exponential decay)](#def-exponential-decay)
- [Definition 3 (Doubling time)](#def-doubling-time)
- [Definition 4 (Half-life)](#def-half-life)

Back to top

## References

\[1\]

Wikipedia contributors, “Exponential growth — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Exponential_growth>

\[2\]

Wikipedia contributors, “Exponential decay — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Exponential_decay>

\[3\]

Wikipedia contributors, “Doubling time — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Doubling_time>

\[4\]

Wikipedia contributors, “Half-life — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Half-life>

\[5\]

Wikipedia contributors, “Carbon-14 — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Carbon-14>
