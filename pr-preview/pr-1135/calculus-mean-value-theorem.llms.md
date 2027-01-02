# Mean Value Theorem

Code

Published

Last modified: 2027-01-02 02:14:11 (PST)

# 1 Largest and smallest values

> **NOTE:**
>
> **Theorem 1 (Extreme value theorem: a continuous function on a closed interval has a largest and a smallest value)** Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) the [closed interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-closed-interval) $[a, b]$. Then there are numbers $u$ and $v$ in $[a, b]$ where $f$ takes its smallest and its largest value [\[1\]](#ref-wikipedia_extreme_value_theorem):
>
> $$f(u) \le f(x)
> \quad \text{and} \quad
> f(x) \le f(v),
> \quad \forall x \in [a, b]
> \tag{1}$$

> **NOTE:**
>
> *Proof*. **The values have an [upper bound](algebra-convexity.llms.md#def-upper-bound).** Suppose that they have none. Then [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) [positive integer](https://morrison-lab.github.io/mcs/chapters/sets.html#def-positive-integer) $n$ there is a number $x_n$ in $[a, b]$ with $f(x_n) > n$. [Some subsequence](algebra-sequences.llms.md#thm-bolzano-weierstrass) $(x_{n_k})$ [converges](algebra-polynomials.llms.md#def-convergent-sequence) to a number $L$. Every $x_{n_k}$ is in the [closed interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-closed-interval) $[a, b]$, so $L$ is too. The function is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$, so the values $f(x_{n_k})$ converge to $f(L)$. But $f(x_{n_k}) > n_k$, so these values grow past every [bound](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-bound). This [contradiction](https://morrison-lab.github.io/mcs/chapters/equivalence-negation.html#def-contradiction) shows that there is an upper bound.
>
> **Some value is the largest.** Let $M$ be the [supremum](algebra-convexity.llms.md#def-supremum) of the values. For every $n$, the number $M - \frac{1}{n}$ is less than $M$, so it is not an [upper bound](algebra-convexity.llms.md#def-upper-bound). So there is a number $x_n$ in $[a, b]$ with $f(x_n) > M - \frac{1}{n}$. As before, some [subsequence](algebra-sequences.llms.md#def-subsequence) $(x_{n_k})$ converges to a number $v$ in $[a, b]$, and the values $f(x_{n_k})$ converge to $f(v)$. Those values lie between $M - \frac{1}{n_k}$ and $M$, so they converge to $M$ as well. A [sequence](https://morrison-lab.github.io/mcs/chapters/functions.html#def-sequence) has only one [limit](algebra-polynomials.llms.md#def-sequence-limit), so $M$ is the value of $f$ at $v$.
>
> **Some value is the smallest.** The function $-f$ is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$ too. It takes its largest value at some $u$, and $f$ takes its smallest value there.

> **NOTE:**
>
> **Example 1 (The interval must include its ends)**
>
> - On $[-1, 2]$, the [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f(x) = x^2$ has its smallest value $0$ at $x = 0$. Its largest value is $4$, at $x = 2$.
> - On $(0, 1]$, the function $f(x) = \frac{1}{x}$ has no largest value: it grows past every [bound](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-bound) as $x$ gets close to $0$. [The theorem](#thm-extreme-value-interval) does not apply, since this [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval) leaves out its left end.

> **NOTE:**
>
> **Lemma 1 (The derivative is zero at a largest or smallest value inside an interval)** Let $c$ be a number strictly between $a$ and $b$. Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) on $[a, b]$ that is [differentiable at](calculus-derivatives.llms.md#def-differentiable) $c$. If $f(c)$ is the largest value of $f$ on $[a, b]$, or the smallest, then the [derivative](calculus-derivatives.llms.md#def-derivative) of $f$ at $c$ is zero [\[2\]](#ref-wikipedia_fermats_theorem_stationary_points):
>
> $$f'(c) = 0
> \tag{2}$$

> **NOTE:**
>
> *Proof*. Suppose first that $f(c)$ is the largest value. Take a step $h$ so small that $c + h$ stays in the [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval). Then $f(c + h)$ is at most $f(c)$. So the [difference quotient](calculus-derivatives.llms.md#def-difference-quotient)
>
> $${\frac{f\mathopen{}\left(c + h\right)\mathclose{} - f\mathopen{}\left(c\right)\mathclose{}}{h}}
> \tag{3}$$
>
> is at most zero for positive $h$, and at least zero for negative $h$. Its [limit](calculus-derivatives.llms.md#def-limit) as $h \to 0$ is $f'(c)$. The positive steps show that this number is at most zero. The negative steps show that it is at least zero. So it is zero.
>
> If $f(c)$ is the smallest value of $f$, then $-f(c)$ is the largest value of $-f$. So the [derivative](calculus-derivatives.llms.md#def-derivative) of $-f$ at $c$ is zero, and that of $f$ is too.

> **NOTE:**
>
> **Example 2 (The derivative need not be zero at an end)**
>
> - On $[0, 4]$, the [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f(x) = x(4 - x)$ has its largest value $4$ at $x = 2$. This number is inside the [interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-interval), and the [derivative](calculus-derivatives.llms.md#def-derivative) $f'(x) = 4 - 2x$ is zero there.
> - On $[0, 1]$, the function $f(x) = x$ has its largest value at $x = 1$, the right end. Its derivative is $1$ everywhere. [The lemma](#lem-zero-derivative-extremum) says nothing about the ends.

# 2 Average and momentary rates of change

> **NOTE:**
>
> **Lemma 2 (Rolle’s theorem: the derivative is zero somewhere between two equal values)** Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$ and [differentiable at](calculus-derivatives.llms.md#def-differentiable) every number strictly between $a$ and $b$. If $f$ has equal values at the two ends, $f(a) = f(b)$, then its [derivative](calculus-derivatives.llms.md#def-derivative) $f'$ is zero at some number $c$ strictly between $a$ and $b$ [\[3\]](#ref-wikipedia_mean_value_theorem):
>
> $$f'(c) = 0
> \tag{4}$$

> **NOTE:**
>
> *Proof*. [The function has a largest and a smallest value](#thm-extreme-value-interval) on $[a, b]$. If either one is taken at a number $c$ strictly between $a$ and $b$, then [the derivative is zero at](#lem-zero-derivative-extremum) $c$.
>
> Otherwise both are taken only at the ends, where the values are equal. So the largest and the smallest value are the same, and $f$ is a [constant function](algebra-polynomials.llms.md#def-constant-function). Then [its derivative is zero](calculus-derivatives.llms.md#thm-deriv-const) at every $c$ strictly between $a$ and $b$.

> **NOTE:**
>
> **Example 3 (One corner is enough to break the theorem)**
>
> - The [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f(x) = x^3 - x$ is $0$ at $x = -1$ and at $x = 1$. Its [derivative](calculus-derivatives.llms.md#def-derivative) $3x^2 - 1$ is zero at $\frac{1}{\sqrt{3}}$ and at $-\frac{1}{\sqrt{3}}$, both between $-1$ and $1$.
> - The [absolute value](algebra-basics.llms.md#def-absolute-value) $f(x) = \mathopen{}\left|x\right|\mathclose{}$ is $1$ at $x = -1$ and at $x = 1$. Its derivative is $-1$ to the left of zero and $1$ to the right, so it is never zero. [Rolle’s theorem](#lem-rolle) does not apply, since $f$ has no derivative at zero.

> **NOTE:**
>
> **Theorem 2 (Mean value theorem: somewhere the derivative equals the average rate of change)** Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$ and [differentiable at](calculus-derivatives.llms.md#def-differentiable) every number strictly between $a$ and $b$. Then there is a number $c$ strictly between $a$ and $b$ where the [derivative](calculus-derivatives.llms.md#def-derivative) of $f$ is its [average rate of change](calculus-derivatives.llms.md#def-difference-quotient) over $[a, b]$ [\[3\]](#ref-wikipedia_mean_value_theorem):
>
> $$f'(c) = \frac{f(b) - f(a)}{b - a}
> \tag{5}$$

> **NOTE:**
>
> *Proof*. Let $g$ be the gap between $f$ and the [line](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane) through $(a, f(a))$ and $(b, f(b))$:
>
> $$g(x) = f(x) - f(a) - \frac{f(b) - f(a)}{b - a} (x - a)
> \tag{6}$$
>
> It is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$, and its [derivative](calculus-derivatives.llms.md#def-derivative) strictly between $a$ and $b$ is
>
> $$g'(x) = f'(x) - \frac{f(b) - f(a)}{b - a}.
> \tag{7}$$
>
> The gap is zero at both ends. So $g'(c) = 0$ for some $c$ strictly between $a$ and $b$. At that $c$, [Equation 7](#eq-mean-value-gap-derivative) gives [Equation 5](#eq-mean-value).

> **NOTE:**
>
> **Example 4 (A tangent line with the slope of the whole climb)** Let $f(x) = x^3$ on $[0, 2]$. Its [average rate of change](calculus-derivatives.llms.md#def-difference-quotient) is
>
> $$\frac{f(2) - f(0)}{2 - 0} = 4.
> \tag{8}$$
>
> The [derivative](calculus-derivatives.llms.md#def-derivative) $3x^2$ equals $4$ at $c = \frac{2}{\sqrt{3}}$, which is about $1.15$ and lies between $0$ and $2$. [Figure 1](#fig-mean-value) shows that the [tangent line](calculus-derivatives.llms.md#def-tangent-line) there has the same [slope](algebra-polynomials.llms.md#def-slope) as the [line](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane) through the two ends.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_grid <- seq(
> >   0,
> >   2,
> >   by = 0.01
> > )
> > average_rate <- 4
> > touch_x <- 2 / sqrt(3)
> > touch_point <- tibble::tibble(
> >   x = touch_x,
> >   height = touch_x^3
> > )
> > line_types <- c("solid", "dashed", "dotted")
> > line_names <- c("x cubed", "line through the ends", "tangent line")
> > line_rows <- tibble::tibble(line = line_names)
> > tibble::tibble(x = x_grid) |>
> >   dplyr::cross_join(line_rows) |>
> >   dplyr::mutate(
> >     height = dplyr::case_when(
> >       line == "x cubed" ~ x^3,
> >       line == "line through the ends" ~ average_rate * x,
> >       line == "tangent line" ~ touch_x^3 + average_rate * (x - touch_x)
> >     ),
> >     line = factor(line, levels = line_names)
> >   ) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "Value",
> >     line = "Line"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = height
> >   ) +
> >   ggplot2::geom_line(ggplot2::aes(linetype = line)) +
> >   ggplot2::geom_point(data = touch_point) +
> >   ggplot2::scale_linetype_manual(values = line_types) +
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
> > x_grid = [step / 100 for step in range(201)]
> > average_rate = 4
> > touch_x = 2 / math.sqrt(3)
> > curve = [x**3 for x in x_grid]
> > ends = [average_rate * x for x in x_grid]
> > tangent = [touch_x**3 + average_rate * (x - touch_x) for x in x_grid]
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > ax.plot(x_grid, curve, color="black", label="x cubed")
> > ax.plot(x_grid, ends, "--", color="black", label="line through the ends")
> > ax.plot(x_grid, tangent, color="black", linestyle=":", label="tangent line")
> > ax.plot(touch_x, touch_x**3, "o", color="black")
> > ax.set_xlabel("Value of x")
> > ax.set_ylabel("Value")
> > fig.legend(loc="outside lower center", ncols=3)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![The cube of x rises from 0 at x = 0 to 8 at x = 2. A dashed line joins the two ends. A dotted line with the same slope touches the curve at one point, near x = 1.15.](calculus-mean-value-theorem_files/figure-html/mean-value-r-1.png)](calculus-mean-value-theorem_files/figure-html/mean-value-r-1.png "Figure 1: The cube of x on [0, 2], the line  through its two ends, and the tangent line with the same slope.")
> >
> > ## Python
> >
> > [![The cube of x rises from 0 at x = 0 to 8 at x = 2. A dashed line joins the two ends. A dotted line with the same slope touches the curve at one point, near x = 1.15.](calculus-mean-value-theorem_files/figure-html/mean-value-python-1.png)](calculus-mean-value-theorem_files/figure-html/mean-value-python-1.png "Figure 1: The cube of x on [0, 2], the line  through its two ends, and the tangent line with the same slope.")
> >
> > Figure 1: The cube of $x$ on $[0, 2]$, the [line](https://morrison-lab.github.io/lads/linear-algebra-affine-maps.html#def-hyperplane) through its two ends, and the [tangent line](calculus-derivatives.llms.md#def-tangent-line) with the same [slope](algebra-polynomials.llms.md#def-slope).

> **NOTE:**
>
> **Example 5 (Two cameras can prove that a car was speeding)**
>
> Two cameras stand $10$ kilometers apart on a road where the fastest legal speed is $110$ kilometers per hour. A car passes the second one $5$ minutes, or $\frac{1}{12}$ of an hour, after the first. Let $f(t)$ be the distance that it has driven at time $t$, and let the car pass the cameras at times $a$ and $b$. Its [average speed](calculus-derivatives.llms.md#def-difference-quotient) is
>
> $$\begin{aligned}
> \frac{f(b) - f(a)}{b - a}
> &= \frac{10}{1/12}
> \\
> &= 120
> \end{aligned}
> \tag{9}$$
>
> kilometers per hour. The speed at a moment is the [derivative](calculus-derivatives.llms.md#def-derivative) $f'(t)$ of the distance. So by the [mean value theorem](#thm-mean-value), the car was driving at exactly $120$ kilometers per hour at some moment between the cameras, even if it was slower at both.

# 3 Functions known by their derivatives

> **NOTE:**
>
> **Theorem 3 (A function is constant on an interval when its derivative is zero there)** Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$. If its [derivative](calculus-derivatives.llms.md#def-derivative) $f'$ is zero at every number strictly between $a$ and $b$, then $f$ keeps its starting value:
>
> $$f(x) = f(a),
> \quad \forall x \in [a, b]
> \tag{10}$$

> **NOTE:**
>
> *Proof*. Take $x$ in $(a, b]$. The [mean value theorem](#thm-mean-value) on $[a, x]$ gives a number $c$ strictly between $a$ and $x$ with
>
> $$f(x) - f(a) = f'(c) (x - a).
> \tag{11}$$
>
> Here $f'(c)$ is zero, so the two values are equal.

> **NOTE:**
>
> **Example 6 (The squares of sine and cosine add up to one)**
>
> Let $f(x) = {\mathopen{}\left({\sin\mathopen{}\left(x\right)\mathclose{}}\right)\mathclose{}}^{2} + {\mathopen{}\left({\cos\mathopen{}\left(x\right)\mathclose{}}\right)\mathclose{}}^{2}$. By the [chain rule](calculus-derivatives.llms.md#thm-chain-rule), its [derivative](calculus-derivatives.llms.md#def-derivative) is
>
> $$f'(x) = 2 \, {\sin\mathopen{}\left(x\right)\mathclose{}} \, {\cos\mathopen{}\left(x\right)\mathclose{}} - 2 \, {\cos\mathopen{}\left(x\right)\mathclose{}} \, {\sin\mathopen{}\left(x\right)\mathclose{}} = 0.
> \tag{12}$$
>
> So $f$ is constant on every [closed interval](https://morrison-lab.github.io/mcs/chapters/subsets.html#def-closed-interval). Its value at $0$ is $1$, so its value is $1$ everywhere.

> **NOTE:**
>
> **Corollary 1 (Two antiderivatives of a function differ by a constant)** Let $F$ and $G$ be two [antiderivatives](calculus-integration.llms.md#def-antiderivative) of the same [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f$ on $[a, b]$. Their gap has zero [derivative](calculus-derivatives.llms.md#def-derivative), and [such a function is constant](#thm-zero-derivative-constant):
>
> $$F(x) - G(x) = F(a) - G(a),
> \quad \forall x \in [a, b]
> \tag{13}$$

> **NOTE:**
>
> *Proof*. The [derivative](calculus-derivatives.llms.md#def-derivative) of $F - G$ is $f - f$. It is zero on $[a, b]$. Also, $F - G$ is continuous. So [it is constant](#thm-zero-derivative-constant).

> **NOTE:**
>
> **Example 7 (Two ways to undo the same derivative)**
>
> Both $F(x) = (x + 1)^2$ and $G(x) = x^2 + 2x$ are [antiderivatives](calculus-integration.llms.md#def-antiderivative) of $2x + 2$. They look different, but [their gap is constant](#cor-antiderivatives-constant):
>
> $$F(x) - G(x) = 1
> \tag{14}$$

> **NOTE:**
>
> **Theorem 4 (A function rises wherever its derivative is positive)** Let $f$ be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) that is [continuous on](calculus-integration.llms.md#def-continuous-on-interval) $[a, b]$. Let $x$ and $y$ be two numbers in $[a, b]$ with $x$ the smaller one, $x < y$. If the [derivative](calculus-derivatives.llms.md#def-derivative) of $f$ is positive at every number strictly between $a$ and $b$, then $f$ is larger at $y$ than at $x$:
>
> $$f(x) < f(y)
> \tag{15}$$
>
> If the derivative is negative at each of those numbers, then $f$ is smaller at $y$ than at $x$.

> **NOTE:**
>
> *Proof*. The [mean value theorem](#thm-mean-value) on $[x, y]$ gives a number $c$ strictly between $x$ and $y$ with
>
> $$f(y) - f(x) = f'(c) (y - x).
> \tag{16}$$
>
> Here $y - x$ is positive. So $f(y) - f(x)$ has the same sign as $f'(c)$.

> **NOTE:**
>
> **Example 8 (The natural logarithm lies below a line)** The [natural logarithm](algebra-exponentials.llms.md#def-natural-log) has [derivative](calculus-derivatives.llms.md#def-derivative) $\frac{1}{x}$, which is positive [for every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $x > 0$. So [it rises](#thm-derivative-sign). The derivative also gives an [upper bound](algebra-convexity.llms.md#def-upper-bound), for every positive $x$:
>
> $${\operatorname{log}\mathopen{}\left\{x\right\}\mathclose{}} \le x - 1
> \tag{17}$$
>
> Both sides are zero at $x = 1$. Let $f(x) = x - 1 - {\operatorname{log}\mathopen{}\left\{x\right\}\mathclose{}}$, with derivative $1 - \frac{1}{x}$.
>
> - **For** $x > 1$: the derivative is positive, so $f$ rises from zero.
> - **For** $x < 1$: the derivative is negative, so $f$ falls to zero.
>
> In both cases $f(x)$ is positive, and $f(1)$ is zero. [Figure 2](#fig-log-below-line) shows the gap.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > x_grid <- seq(
> >   0.1,
> >   4,
> >   by = 0.01
> > )
> > line_names <- c("x - 1", "log x")
> > line_types <- c("solid", "dashed")
> > line_rows <- tibble::tibble(line = line_names)
> > tibble::tibble(x = x_grid) |>
> >   dplyr::cross_join(line_rows) |>
> >   dplyr::mutate(
> >     height = dplyr::if_else(
> >       line == "log x",
> >       log(x),
> >       x - 1
> >     ),
> >     line = factor(line, levels = line_names)
> >   ) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "Value",
> >     line = "Line"
> >   ) |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = x,
> >     y = height,
> >     linetype = line
> >   ) +
> >   ggplot2::geom_line() +
> >   ggplot2::scale_linetype_manual(values = line_types) +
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
> > x_grid = [step / 100 for step in range(10, 401)]
> > straight = [x - 1 for x in x_grid]
> > logarithm = [math.log(x) for x in x_grid]
> >
> > fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
> > ax.plot(x_grid, straight, color="black", label="x - 1")
> > ax.plot(x_grid, logarithm, color="black", linestyle="--", label="log x")
> > ax.set_xlabel("Value of x")
> > ax.set_ylabel("Value")
> > fig.legend(loc="outside lower center", ncols=2)
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![A solid line, x - 1, touches the dashed curve of log x at x = 1, where both are zero. The line is above the curve at every other x from 0.1 to 4.](calculus-mean-value-theorem_files/figure-html/log-below-line-r-3.png)](calculus-mean-value-theorem_files/figure-html/log-below-line-r-3.png "Figure 2: The natural logarithm and x - 1 for x from 0.1 to 4.")
> >
> > ## Python
> >
> > [![A solid line, x - 1, touches the dashed curve of log x at x = 1, where both are zero. The line is above the curve at every other x from 0.1 to 4.](calculus-mean-value-theorem_files/figure-html/log-below-line-python-1.png)](calculus-mean-value-theorem_files/figure-html/log-below-line-python-1.png "Figure 2: The natural logarithm and x - 1 for x from 0.1 to 4.")
> >
> > Figure 2: The [natural logarithm](algebra-exponentials.llms.md#def-natural-log) and $x - 1$ for $x$ from $0.1$ to $4$.

Back to top

## References

\[1\]

Wikipedia contributors, “Extreme value theorem — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Extreme_value_theorem>

\[2\]

Wikipedia contributors, “Fermat’s theorem (stationary points) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Fermat%27s_theorem_(stationary_points)>

\[3\]

Wikipedia contributors, “Mean value theorem — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Mean_value_theorem>
