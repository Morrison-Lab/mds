# Complex Numbers

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-02 08:22:44 (PST)

# 1 The imaginary unit

> **NOTE:**
>
> **Definition 1 (Imaginary unit)** The **imaginary unit** $i$ is a number whose square is $-1$ [\[1\]](#ref-wikipedia_imaginary_unit):
>
> $$i^2 \stackrel{\text{def}}{=}-1.$$
>
> Apart from that one rule, $i$ obeys the usual rules of arithmetic:
>
> - sums and products with $i$ are [commutative](algebra-sums.llms.md#def-commutative);
> - sums and products with $i$ are [associative](algebra-sums.llms.md#def-associative);
> - multiplication [distributes](algebra-sums.llms.md#def-distributive) over addition.

Axler [\[2, Definition 1.1, p. 2\]](#ref-axler2024linear) makes this idea rigorous: it defines a complex number as an ordered pair $(a, b)$ of real numbers, written $a + bi$, defines addition and multiplication of such pairs, writes $0 + 1i$ as $i$, and leaves it to the reader to verify that $i^2 = -1$.

> **NOTE:**
>
> **Example 1 (Powers of the imaginary unit)** The powers of $i$ repeat in a cycle of four:
>
> $$\begin{aligned}
> i^3
> &= i^2 \cdot i
> && \text{(split off one factor of } i \text{)}
> \\
> &= (-1) \cdot i
> && \text{(}\href{#def-imaginary-unit}{\text{Definition~1}}\text{)}
> \\
> &= -i
> && \text{(multiply)}
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> i^4
> &= i^2 \cdot i^2
> && \text{(split the power into two squares)}
> \\
> &= (-1) \cdot(-1)
> && \text{(}\href{#def-imaginary-unit}{\text{Definition~1}}\text{, twice)}
> \\
> &= 1
> && \text{(multiply)}
> \end{aligned}$$
>
> so the cycle starts again:
>
> $$\begin{aligned}
> i^5
> &= i^4 \cdot i
> && \text{(split off one factor of } i \text{)}
> \\
> &= 1 \cdot i
> && \text{(} i^4 = 1 \text{)}
> \\
> &= i
> && \text{(multiply)}
> \end{aligned}$$
>
> and the powers run $i, -1, -i, 1, i, \ldots$.

> **NOTE:**
>
> **Example 2 (No real number squares to** $-1$) The imaginary unit is not a real number, because the square of every real number $x$ is at least $0$:
>
> - if $x \ge 0$, then $x^2 = x \cdot x$ is a product of two nonnegative numbers, so $x^2 \ge 0$;
> - if $x < 0$, then $x^2 = x \cdot x$ is a product of two negative numbers, so $x^2 > 0$.
>
> For instance, $3^2 = 9$ and $(-3)^2 = 9$; neither is $-1$. So the equation $x^2 = -1$ has no real solution, and [Definition 1](#def-imaginary-unit) introduces a new number to solve it.

> **NOTE:**
>
> **Theorem 1 (The number** $-i$ also squares to $-1$) $$(-i)^2 = -1.$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> (-i)^2
> &= (-1)^2\,i^2
> && \text{(} -i = (-1) \cdot i \text{, and } (ab)^2 = a^2 b^2 \text{ because products commute and associate)}
> \\
> &= 1 \cdot(-1)
> && \text{(} (-1)^2 = 1 \text{ and }\href{#def-imaginary-unit}{\text{Definition~1}}\text{)}
> \\
> &= -1
> && \text{(multiply)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 3 (Squaring** $i$ and $-i$ in R) R has the imaginary unit as `1i`. The code below squares it and its negative.
>
> ``` downlit
> squares <- c(i = (1i)^2, minus_i = (-1i)^2)
> squares
> #>       i minus_i 
> #> -1+0i -1+0i
> ```
>
> Both squares have real part -1 and imaginary part 0, as [Definition 1](#def-imaginary-unit) and [Theorem 1](#thm-negative-imaginary-unit) say.

> **NOTE:**
>
> *Remark 1* (The rule does not tell $i$ from $-i$). Because $-i$ obeys the same rule as $i$ ([Theorem 1](#thm-negative-imaginary-unit)), the rule $i^2 = -1$ does not single one of them out. The symbol $i$ names one of these two square roots of $-1$, chosen once and for all.

# 2 Complex numbers and their arithmetic

> **NOTE:**
>
> **Definition 2 (Complex number)** A **complex number** [\[3\]](#ref-wikipedia_complex_number) is a number of the form
>
> $$z = a + b\,i,$$
>
> where $a$ and $b$ are real numbers and $i$ is the imaginary unit ([Definition 1](#def-imaginary-unit)). The set of all complex numbers is $\mathbb{C}\stackrel{\text{def}}{=}\{a + b\,i : a, b \in \mathbb{R}\}$.

> **NOTE:**
>
> **Definition 3 (Real part)** The **real part** of a complex number $z = a + b\,i$ ([Definition 2](#def-complex-number)) is $\operatorname{Re} z \stackrel{\text{def}}{=}a$.

> **NOTE:**
>
> **Definition 4 (Imaginary part)** The **imaginary part** of a complex number $z = a + b\,i$ ([Definition 2](#def-complex-number)) is $\operatorname{Im} z \stackrel{\text{def}}{=}b$.

> **NOTE:**
>
> **Definition 5 (Equal complex numbers)** Two complex numbers ([Definition 2](#def-complex-number)) are **equal** exactly when their real parts ([Definition 3](#def-real-part)) are equal and their imaginary parts ([Definition 4](#def-imaginary-part)) are equal.

Axler [\[2, Definition 1.1, p. 2\]](#ref-axler2024linear) defines $\mathbb{C}$ as the set of ordered pairs $(a, b)$ of real numbers, written $a + bi$, and Axler [\[2, Definition 4.1, p. 120\]](#ref-axler2024linear) defines the real and imaginary parts.

> **NOTE:**
>
> **Example 4 (Real and imaginary parts)** For $z = 2 - 5\,i$, the real part is $\operatorname{Re} z = 2$ and the imaginary part is $\operatorname{Im} z = -5$: the imaginary part is the real number $-5$, not $-5\,i$.
>
> The numbers $1 + i$ and $1 - i$ have the same real part, $1$, but different imaginary parts, $1$ and $-1$, so they are different complex numbers.
>
> The real number $7$ is the complex number $7 + 0\,i$, with real part $7$ and imaginary part $0$.

> **NOTE:**
>
> **Theorem 2 (Every real number is a complex number)** A complex number $z$ is a real number exactly when $\operatorname{Im} z = 0$. In particular, every real number $a$ is the complex number $a + 0\,i$, with $\operatorname{Re} a = a$ and $\operatorname{Im} a = 0$, so $\mathbb{R}$ is a subset of $\mathbb{C}$.

> **NOTE:**
>
> *Proof*. Let $a$ be a real number. Since $0\,i = 0$,
>
> $$\begin{aligned}
> a + 0\,i
> &= a + 0
> && \text{(} 0\,i = 0 \text{)}
> \\
> &= a
> && \text{(}\href{algebra-sums.html#thm-add-ident}{\text{Theorem~1 in Sums, Products and Quotients}}\text{)}
> \end{aligned}$$
>
> so $a$ is the complex number $a + 0\,i$, whose imaginary part is $0$. The real part of $a + 0\,i$ is $a$, and by the equality rule in [Definition 5](#def-complex-equality) no other pair of real and imaginary parts gives the same number.
>
> Conversely, if $z = a + b\,i$ has $b = \operatorname{Im} z = 0$, then $z = a + 0\,i = a$ by the same calculation, so $z$ is real.

> **NOTE:**
>
> **Example 5 (Which complex numbers are real)** R stores complex numbers as a real part and an imaginary part. The code below converts the real number $7$ to a complex number and reads the parts of three complex numbers.
>
> ``` downlit
> z <- c(as.complex(7), 2 - 5i, 3 + 0i)
> data.frame(z = z, re = Re(z), im = Im(z), is_real = Im(z) == 0)
> ```
>
> The real number $7$ becomes the complex number 7+0i, with imaginary part 0. Of the 3 numbers, 2 have imaginary part $0$, and by [Theorem 2](#thm-reals-in-complex) these are the real ones. The number $2 - 5\,i$ is not real, because its imaginary part is -5.

> **NOTE:**
>
> **Theorem 3 (Adding and multiplying complex numbers)** For real numbers $a, b, c, d$:
>
> $$(a + b\,i) + (c + d\,i) = (a + c) + (b + d)\,i$$
>
> and
>
> $$(a + b\,i)(c + d\,i) = (ac - bd) + (ad + bc)\,i.$$

> **NOTE:**
>
> *Proof*. **Sum.**
>
> $$\begin{aligned}
> (a + b\,i) + (c + d\,i)
> &= a + c + b\,i + d\,i
> && \text{(rearrange the terms)}
> \\
> &= (a + c) + (b + d)\,i
> && \text{(factor out } i \text{)}
> \end{aligned}$$
>
> **Product.**
>
> $$\begin{aligned}
> (a + b\,i)(c + d\,i)
> &= ac + ad\,i + bc\,i + bd\,i^2
> && \text{(distribute)}
> \\
> &= ac + ad\,i + bc\,i - bd
> && \text{(}\href{#def-imaginary-unit}{\text{Definition~1}}\text{)}
> \\
> &= (ac - bd) + (ad + bc)\,i
> && \text{(group the real terms and the terms with } i \text{)}
> \end{aligned}$$

Axler [\[2, Definition 1.1, p. 2\]](#ref-axler2024linear) takes these two formulas as the definitions of addition and multiplication.

> **NOTE:**
>
> **Example 6 (Adding and multiplying two complex numbers)** Let $w = 1 + 2\,i$ and $z = 3 - i$. Their sum is
>
> $$\begin{aligned}
> w + z
> &= (1 + 3) + (2 + (-1))\,i
> && \text{(}\href{#thm-complex-arithmetic}{\text{Theorem~3}}\text{, sum)}
> \\
> &= 4 + i
> && \text{(add)}
> \end{aligned}$$
>
> and their product, multiplying out directly, is
>
> $$\begin{aligned}
> w z
> &= 1 \cdot 3 + 1 \cdot(-i) + 2\,i \cdot 3 + 2\,i \cdot(-i)
> && \text{(distribute)}
> \\
> &= 3 - i + 6\,i - 2\,i^2
> && \text{(multiply)}
> \\
> &= 3 - i + 6\,i + 2
> && \text{(}\href{#def-imaginary-unit}{\text{Definition~1}}\text{)}
> \\
> &= (3 + 2) + (-1 + 6)\,i
> && \text{(group the real terms and the terms with } i \text{)}
> \\
> &= 5 + 5\,i
> && \text{(add)}
> \end{aligned}$$
>
> The product formula in [Theorem 3](#thm-complex-arithmetic) gives the same answer: with $a = 1$, $b = 2$, $c = 3$ and $d = -1$,
>
> $$\begin{aligned}
> ac - bd &= 3 - (-2) \\
> &= 5
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> ad + bc &= -1 + 6 \\
> &= 5.
> \end{aligned}$$

# 3 Conjugates and absolute values

> **NOTE:**
>
> **Definition 6 (Complex conjugate)** The **complex conjugate** [\[4\]](#ref-wikipedia_complex_conjugate) of a complex number $z = a + b\,i$ ([Definition 2](#def-complex-number)) is
>
> $$\overline{z} \stackrel{\text{def}}{=}a - b\,i.$$

Axler [\[2, Definition 4.2, p. 120\]](#ref-axler2024linear) gives the same definition, as $\overline{z} = \operatorname{Re} z - (\operatorname{Im} z)\,i$.

> **NOTE:**
>
> **Example 7 (Complex conjugates)**
>
> - $\overline{3 + 4\,i} = 3 - 4\,i$.
>
> - $$\begin{aligned}
>   \overline{-2\,i} &= \overline{0 + (-2)\,i} \\
>   &= 0 - (-2)\,i \\
>   &= 2\,i.
>   \end{aligned}$$
>
> - $$\begin{aligned}
>   \overline{5} &= \overline{5 + 0\,i} \\
>   &= 5 - 0\,i \\
>   &= 5:
>   \end{aligned}$$
>
>   a real number is its own complex conjugate. A complex number with a nonzero imaginary part, such as $3 + 4\,i$, is not.

> **NOTE:**
>
> **Definition 7 (Absolute value of a complex number, modulus)** The **absolute value**, or **modulus** [\[3\]](#ref-wikipedia_complex_number), of a complex number $z = a + b\,i$ ([Definition 2](#def-complex-number)) is
>
> $$\mathopen{}\left|z\right|\mathclose{} \stackrel{\text{def}}{=}\sqrt{a^2 + b^2}.$$

Axler [\[2, Definition 4.2, p. 120\]](#ref-axler2024linear) gives the same definition.

> **NOTE:**
>
> **Example 8 (Absolute values of complex numbers)**
>
> - $$\begin{aligned}
>   \mathopen{}\left|3 + 4\,i\right|\mathclose{} &= \sqrt{3^2 + 4^2} \\
>   &= \sqrt{25} \\
>   &= 5.
>   \end{aligned}$$
>
> - $$\begin{aligned}
>   \mathopen{}\left|-2\,i\right|\mathclose{} &= \sqrt{0^2 + (-2)^2} \\
>   &= \sqrt{4} \\
>   &= 2.
>   \end{aligned}$$
>
> - For a real number $a = a + 0\,i$,
>
>   $$\begin{aligned}
>   \mathopen{}\left|a\right|\mathclose{} &= \sqrt{a^2 + 0^2} \\
>   &= \sqrt{a^2},
>   \end{aligned}$$
>
>   which is the usual absolute value of $a$; for instance,
>
>   $$\begin{aligned}
>   \mathopen{}\left|-3\right|\mathclose{} &= \sqrt{9} \\
>   &= 3.
>   \end{aligned}$$

> **NOTE:**
>
> **Theorem 4 (A complex number times its conjugate)** For every complex number $z$,
>
> $$z\,\overline{z} = \mathopen{}\left|z\right|\mathclose{}^2.$$
>
> In particular, $z\,\overline{z}$ is a nonnegative real number.

> **NOTE:**
>
> *Proof*. Write $z = a + b\,i$ with $a, b$ real. Then
>
> $$\begin{aligned}
> z\,\overline{z}
> &= (a + b\,i)(a - b\,i)
> && \text{(}\href{#def-complex-conjugate}{\text{Definition~6}}\text{)}
> \\
> &= a^2 - ab\,i + ab\,i - b^2\,i^2
> && \text{(distribute)}
> \\
> &= a^2 - b^2\,i^2
> && \text{(cancel } ab\,i \text{)}
> \\
> &= a^2 + b^2
> && \text{(}\href{#def-imaginary-unit}{\text{Definition~1}}\text{)}
> \\
> &= \mathopen{}\left|z\right|\mathclose{}^2
> && \text{(}\href{#def-complex-modulus}{\text{Definition~7}}\text{)}
> \end{aligned}$$

Axler [\[2, result 4.4, p. 121\]](#ref-axler2024linear) lists this identity among the properties of complex numbers.

> **NOTE:**
>
> **Example 9 (Multiplying** $3 + 4\,i$ by its conjugate) $$\begin{aligned}
> &(3 + 4\,i)(3 - 4\,i)
> \\
> &= 9 - 12\,i + 12\,i - 16\,i^2
> && \text{(distribute)}
> \\
> &= 9 - 16\,i^2
> && \text{(cancel } 12\,i \text{)}
> \\
> &= 9 + 16
> && \text{(}\href{#def-imaginary-unit}{\text{Definition~1}}\text{)}
> \\
> &= 25
> && \text{(add)}
> \end{aligned}$$
>
> which is $\mathopen{}\left|3 + 4\,i\right|\mathclose{}^2 = 5^2$ from [Example 8](#exm-complex-modulus), as [Theorem 4](#thm-conj-product) says.

# 4 Polynomials with complex coefficients

> **NOTE:**
>
> **Definition 8 (Complex polynomial)** A **complex polynomial** is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $g: \mathbb{C}\to \mathbb{C}$ that can be written as
>
> $${g\mathopen{}\left(z\right)\mathclose{}} = {a_{d}} z^{d} + {a_{d- 1}} z^{d- 1} + \cdots + {a_{1}} z+ {a_{0}}
> \tag{1}$$
>
> for some [integer](https://morrison-lab.github.io/mcs/chapters/divisibility.html#def-integers) $d\ge 0$ and [complex numbers](#def-complex-number) ${a_{0}}, \ldots, {a_{d}}$ with ${a_{d}} \ne 0$ [\[2, Ch. 4, p. 122\]](#ref-axler2024linear), [\[5\]](#ref-wikipedia_complex_polynomial).

> **NOTE:**
>
> **Example 10 (A complex polynomial of degree two)** Let
>
> $${g\mathopen{}\left(z\right)\mathclose{}} = \mathopen{}\left(2 + i\right)\mathclose{} z^2 + 3 z- i.
> \tag{2}$$
>
> This [function](https://morrison-lab.github.io/mcs/functions.html#def-function) is a [complex polynomial](#def-complex-polynomial) with $d= 2$. In the notation of [Equation 1](#eq-complex-polynomial), the [complex numbers](#def-complex-number) in [Equation 2](#eq-exm-complex-polynomial) are:
>
> - ${a_{2}} = 2 + i$, which multiplies $z^2$;
> - ${a_{1}} = 3$, which multiplies $z$;
> - ${a_{0}} = -i$, which stands alone.

> **NOTE:**
>
> *Remark 2* (The words for real polynomials carry over). A [polynomial](algebra-polynomials.llms.md#def-polynomial) takes [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) to real numbers, and a [complex polynomial](#def-complex-polynomial) takes [complex numbers](#def-complex-number) to complex numbers. The same words describe both: the numbers ${a_{0}}, \ldots, {a_{d}}$ are the [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) of $g$, and $d$ is the [degree](algebra-polynomials.llms.md#def-polynomial-degree) of $g$. The real numbers [are among the complex numbers](#thm-reals-in-complex), so the coefficients of a complex polynomial can all be real numbers.

> **NOTE:**
>
> **Definition 9 (Root of a polynomial)** A **root** of a [complex polynomial](#def-complex-polynomial) is a [complex number](#def-complex-number) at which that [polynomial](algebra-polynomials.llms.md#def-polynomial) [equals](#def-complex-equality) $0$ [\[2, Definition 4.5, p. 122\]](#ref-axler2024linear), [\[6\]](#ref-wiktionary_root). In symbols, $r$ is a root of $g$ when
>
> $${g\mathopen{}\left(r\right)\mathclose{}} = 0.
> \tag{3}$$

> **NOTE:**
>
> **Example 11 (A polynomial with no real roots)** Let ${g\mathopen{}\left(z\right)\mathclose{}} = z^2 + 1$, a [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) $2$ whose [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) are all [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). The [square](algebra-basics.llms.md#def-square) of a real number [is never negative](#exm-no-real-imaginary-unit), so no real number is a [root](#def-polynomial-root) of $g$. The [imaginary unit](#def-imaginary-unit) $i$ is a root:
>
> $$\begin{aligned}
> {g\mathopen{}\left(i\right)\mathclose{}}
> &= i^2 + 1
> && \text{(substitute } z= i\text{)}
> \\
> &= -1 + 1
> && \text{(} i^2 = -1 \text{)}
> \\
> &= 0
> && \text{(add)}
> \end{aligned}
> \tag{4}$$
>
> [The square of](#thm-negative-imaginary-unit) $-i$ is $-1$ too, so $-i$ is a root too:
>
> $$\begin{aligned}
> {g\mathopen{}\left(-i\right)\mathclose{}}
> &= {\mathopen{}\left(-i\right)\mathclose{}}^{2} + 1
> && \text{(substitute } z= -i\text{)}
> \\
> &= -1 + 1
> && \text{(} {\mathopen{}\left(-i\right)\mathclose{}}^{2} = -1 \text{)}
> \\
> &= 0
> && \text{(add)}
> \end{aligned}
> \tag{5}$$
>
> [Figure 1](#fig-polynomial-root) shows the [modulus](#def-complex-modulus) $\mathopen{}\left|{g\mathopen{}\left(z\right)\mathclose{}}\right|\mathclose{}$ along two lines of [complex numbers](#def-complex-number). On the real numbers, $z= t$, the modulus is $t^2 + 1$, which is never less than $1$. On the multiples of the imaginary unit, $z= ti$, the modulus is $\mathopen{}\left|1 - t^2\right|\mathclose{}$, which is $0$ at $t= 1$ and at $t= -1$.
>
> Show code
>
> ``` downlit
> t_values <- seq(-2, 2, length.out = 401)
> line_names <- c("z = t", "z = t i")
> line_types <- c("z = t" = "dashed", "z = t i" = "solid")
>
> modulus_curves <- tidyr::expand_grid(line = line_names, t = t_values) |>
>   dplyr::mutate(
>     z = dplyr::if_else(line == "z = t", t + 0i, t * 1i),
>     modulus = Mod(z^2 + 1)
>   ) |>
>   labelled::set_variable_labels(
>     t = "Multiplier, t",
>     modulus = "Modulus of the polynomial, |g(z)|"
>   )
> root_t <- c(-1, 1)
> roots <- tibble::tibble(t = root_t, modulus = 0)
>
> modulus_curves |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = t, y = modulus) +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_line(ggplot2::aes(linetype = line)) +
>   ggplot2::geom_point(data = roots, colour = "firebrick", size = 2) +
>   ggplot2::scale_linetype_manual(values = line_types) +
>   ggplot2::labs(linetype = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Two curves for t from -2 to 2. The dashed curve, for real numbers z = t, is a parabola with its lowest point at height 1, so it never touches the horizontal axis. The solid curve, for z = t i, has a peak of height 1 at t = 0 and touches the horizontal axis at two marked points, t = -1 and t = 1.](algebra-complex_files/figure-html/fig-polynomial-root-1.png)](algebra-complex_files/figure-html/fig-polynomial-root-1.png "Figure 1: Modulus of the polynomial along the real numbers and along the multiples of the imaginary unit")
> >
> > Figure 1: Modulus of the polynomial along the real numbers and along the multiples of the imaginary unit

> **NOTE:**
>
> **Theorem 5 (Fundamental theorem of algebra: every complex polynomial of degree at least one has a root)** Every [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) at least one has a [root](#def-polynomial-root) among the [complex numbers](#def-complex-number) [\[2, Result 4.12, p. 125\]](#ref-axler2024linear). In symbols, if $g$ is a complex polynomial of degree $d\ge 1$, then
>
> $${g\mathopen{}\left(r\right)\mathclose{}} = 0 \text{ for some } r\in \mathbb{C}.
> \tag{6}$$

> **NOTE:**
>
> **Example 12 (A root among the complex numbers)** Let ${g\mathopen{}\left(z\right)\mathclose{}} = z^2 - 2 z+ 2$, a [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) $2$. By [Theorem 5](#thm-fundamental-algebra), it has a [root](#def-polynomial-root) among the [complex numbers](#def-complex-number). One root is $1 + i$:
>
> $$\begin{aligned}
> {g\mathopen{}\left(1 + i\right)\mathclose{}}
> &= {\mathopen{}\left(1 + i\right)\mathclose{}}^{2} - 2 \mathopen{}\left(1 + i\right)\mathclose{} + 2
> && \text{(substitute } z= 1 + i\text{)}
> \\
> &= \mathopen{}\left(1 + 2 i+ i^2\right)\mathclose{} - 2 \mathopen{}\left(1 + i\right)\mathclose{} + 2
> && \text{(square of a sum)}
> \\
> &= \mathopen{}\left(1 + 2 i- 1\right)\mathclose{} - 2 \mathopen{}\left(1 + i\right)\mathclose{} + 2
> && \text{(} i^2 = -1 \text{)}
> \\
> &= 2 i- 2 \mathopen{}\left(1 + i\right)\mathclose{} + 2
> && \text{(add inside the parentheses)}
> \\
> &= 2 i- 2 - 2 i+ 2
> && \text{(distribute)}
> \\
> &= 0
> && \text{(add)}
> \end{aligned}
> \tag{7}$$

> **NOTE:**
>
> *Remark 3* (These notes do not prove the fundamental theorem of algebra). Axler [\[2, Result 4.12, p. 125\]](#ref-axler2024linear) proves the [fundamental theorem of algebra](#thm-fundamental-algebra), and says that every proof of it needs some analysis. The proof shows that there is a [root](#def-polynomial-root), but it does not give a way to find one.

> **NOTE:**
>
> **Theorem 6 (Every complex polynomial of degree at least one is a product of polynomials of degree one)** Every [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) at least one is its [leading coefficient](algebra-polynomials.llms.md#def-polynomial-leading-coefficient) times [polynomials](algebra-polynomials.llms.md#def-polynomial) of degree one, as many of them as its degree. In symbols, if $g$ has degree $d\ge 1$ and leading coefficient ${a_{d}}$, then there are [complex numbers](#def-complex-number) $r_1, \ldots, r_{d}$ with
>
> $${g\mathopen{}\left(z\right)\mathclose{}} = {a_{d}} {\mathopen{}\left(z - r_1\right)\mathclose{}} {\mathopen{}\left(z - r_2\right)\mathclose{}} \cdots {\mathopen{}\left(z - r_{d}\right)\mathclose{}}
> \quad \text{for every } z\in \mathbb{C}.
> \tag{8}$$
>
> The list $r_1, \ldots, r_{d}$ is unique except for its order [\[2, Result 4.13, p. 126\]](#ref-axler2024linear).

> **NOTE:**
>
> **Example 13 (Factoring a polynomial whose leading coefficient is two)** The [complex polynomial](#def-complex-polynomial) ${g\mathopen{}\left(z\right)\mathclose{}} = 2 z^2 + 2$ has [degree](algebra-polynomials.llms.md#def-polynomial-degree) $d= 2$ and [leading coefficient](algebra-polynomials.llms.md#def-polynomial-leading-coefficient) ${a_{2}} = 2$. It is $2$ times two [polynomials](algebra-polynomials.llms.md#def-polynomial) of degree one, with $r_1 = i$ and $r_2 = -i$:
>
> $$\begin{aligned}
> 2 {\mathopen{}\left(z - i\right)\mathclose{}} {\mathopen{}\left(z - \mathopen{}\left(-i\right)\mathclose{}\right)\mathclose{}}
> &= 2 {\mathopen{}\left(z - i\right)\mathclose{}} \mathopen{}\left(z+ i\right)\mathclose{}
> && \text{(} -\mathopen{}\left(-i\right)\mathclose{} = i\text{)}
> \\
> &= \mathopen{}\left(2 z- 2 i\right)\mathclose{} \mathopen{}\left(z+ i\right)\mathclose{}
> && \text{(distribute the } 2 \text{)}
> \\
> &= 2 z^2 + 2 zi- 2 iz- 2 i^2
> && \text{(multiply out)}
> \\
> &= 2 z^2 - 2 i^2
> && \text{(the two middle terms add up to } 0 \text{)}
> \\
> &= 2 z^2 + 2
> && \text{(} i^2 = -1 \text{)}
> \end{aligned}
> \tag{9}$$

> **NOTE:**
>
> **Definition 10 (Multiplicity of a root)** The **multiplicity** of a [root](#def-polynomial-root) $r$ of a [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) $d$ is the number of times that $r$ appears in the list $r_1, \ldots, r_{d}$ that [Theorem 6](#thm-complex-factorization) gives [\[7\]](#ref-wikipedia_multiplicity), [\[8\]](#ref-wiktionary_multiplicity).

> **NOTE:**
>
> **Example 14 (A root of multiplicity two and a root of multiplicity one)** Let ${g\mathopen{}\left(z\right)\mathclose{}} = 5 {\mathopen{}\left(z - 3\right)\mathclose{}} {\mathopen{}\left(z - 3\right)\mathclose{}} {\mathopen{}\left(z - i\right)\mathclose{}}$. This [product](#thm-complex-arithmetic) has the form in [Theorem 6](#thm-complex-factorization) with $d= 3$ and ${a_{3}} = 5$, so the list there is $3, 3, i$. The [root](#def-polynomial-root) $3$ appears in the list twice, so its [multiplicity](#def-root-multiplicity) is $2$. The root $i$ appears once, so its multiplicity is $1$.

> **NOTE:**
>
> **Corollary 1 (The multiplicities of the roots of a complex polynomial add up to its degree)** If a [complex polynomial](#def-complex-polynomial) has [degree](algebra-polynomials.llms.md#def-polynomial-degree) at least one, then by [Theorem 6](#thm-complex-factorization) the [multiplicities](#def-root-multiplicity) of its different [roots](#def-polynomial-root) add up to its degree. In symbols, if $g$ has degree $d\ge 1$, then
>
> $$\sum_{r\in \mathbb{C}: \, {g\mathopen{}\left(r\right)\mathclose{}} = 0} \mathopen{}\left(\text{multiplicity of } r\right)\mathclose{} = d.
> \tag{10}$$

> **NOTE:**
>
> *Proof*. By [Equation 8](#eq-complex-factorization), ${g\mathopen{}\left(z\right)\mathclose{}}$ is a [product](#thm-complex-arithmetic) of ${a_{d}}$ and the $d$ factors $z- r_1, \ldots, z- r_{d}$. A product of [complex numbers](#def-complex-number) is zero exactly when one of its factors is zero. The [leading coefficient](algebra-polynomials.llms.md#def-polynomial-leading-coefficient) ${a_{d}}$ is not zero. So $z$ is a [root](#def-polynomial-root) of $g$ exactly when $z$ is in the list $r_1, \ldots, r_{d}$.
>
> The [multiplicity of a root](#def-root-multiplicity) counts the places that the root takes in this list. Each of the $d$ places holds exactly one root, so the [multiplicities](#def-root-multiplicity) add up to $d$.

> **NOTE:**
>
> **Example 15 (Four roots, two of them different)** Let ${g\mathopen{}\left(z\right)\mathclose{}} = z^4 + 2 z^2 + 1$, a [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) $4$. It factors as
>
> $$\begin{aligned}
> z^4 + 2 z^2 + 1
> &= {\mathopen{}\left(z^2 + 1\right)\mathclose{}}^{2}
> && \text{(square of a sum)}
> \\
> &= {\mathopen{}\left(z^2 - i^2\right)\mathclose{}}^{2}
> && \text{(} i^2 = -1 \text{)}
> \\
> &= {\mathopen{}\left({\mathopen{}\left(z - i\right)\mathclose{}} \mathopen{}\left(z+ i\right)\mathclose{}\right)\mathclose{}}^{2}
> && \text{(difference of two squares)}
> \\
> &= {\mathopen{}\left(z - i\right)\mathclose{}} {\mathopen{}\left(z - i\right)\mathclose{}} \mathopen{}\left(z+ i\right)\mathclose{} \mathopen{}\left(z+ i\right)\mathclose{}
> && \text{(reorder the factors)}
> \end{aligned}
> \tag{11}$$
>
> The list of [Theorem 6](#thm-complex-factorization) is therefore $i, i, -i, -i$. The two different [roots](#def-polynomial-root) are $i$ and $-i$. Each root has [multiplicity](#def-root-multiplicity) $2$. The multiplicities add up to the degree, $2 + 2 = 4$. [Figure 2](#fig-count-roots) places the two roots by their [real part](#def-real-part) and [imaginary part](#def-imaginary-part).
>
> Show code
>
> ``` downlit
> imaginary_part <- c(1, -1)
> root_label <- c("i: multiplicity 2", "-i: multiplicity 2")
> two_roots <- tibble::tibble(
>   real_part = 0, imaginary_part = imaginary_part, label = root_label
> ) |>
>   labelled::set_variable_labels(
>     real_part = "Real part", imaginary_part = "Imaginary part"
>   )
> axis_limits <- c(-2, 2)
>
> two_roots |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = real_part, y = imaginary_part, label = label) +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_vline(xintercept = 0, colour = "grey60") +
>   ggplot2::geom_point(colour = "firebrick", size = 3) +
>   ggplot2::geom_text(hjust = 0, nudge_x = 0.08) +
>   ggplot2::coord_equal(xlim = axis_limits, ylim = axis_limits)
> ```
>
> > **NOTE:**
> >
> > [![A plane with the real part on the horizontal axis and the imaginary part on the vertical axis. Two points lie on the vertical axis: the root i at height 1 and the root -i at height -1. Each is labeled "multiplicity 2".](algebra-complex_files/figure-html/fig-count-roots-1.png)](algebra-complex_files/figure-html/fig-count-roots-1.png "Figure 2: The two different roots, each labeled with its multiplicity")
> >
> > Figure 2: The two different roots, each labeled with its multiplicity

# 5 Exponentials of imaginary numbers and polar form

> **NOTE:**
>
> **Exercise 1 (A sequence that approaches a complex number)** For each [positive integer](https://morrison-lab.github.io/mcs/number-systems.html#def-positive-integer) $n$, let
>
> $$z_{n} \stackrel{\text{def}}{=}\mathopen{}\left(1 + \frac{1}{n}\right)\mathclose{} + \frac{2}{n}\,i.
> \tag{12}$$
>
> What number do the terms approach as $n$ grows?

> **NOTE:**
>
> *Solution 1*. The [real part](#def-real-part) $1 + 1/n$ approaches $1$, and the [imaginary part](#def-imaginary-part) $2/n$ approaches $0$. So the terms approach $1 + 0\,i= 1$.
>
> For example, $z_{10} = 1.1 + 0.2\,i$ and $z_{1000} = 1.001 + 0.002\,i$.

> **NOTE:**
>
> **Definition 11 (Limit of a sequence of complex numbers)**
>
> The **limit** of a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) of [complex numbers](#def-complex-number) is the complex number whose [real part](#def-real-part) is the [limit](algebra-polynomials.llms.md#def-sequence-limit) of the real parts and whose [imaginary part](#def-imaginary-part) is the limit of the imaginary parts, when both of those limits exist [\[9\]](#ref-wikipedia_limit_of_a_sequence). In symbols, for [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $a_{n}$ and $b_{n}$:
>
> $$\lim_{n\to \infty} \mathopen{}\left(a_{n} + b_{n}\,i\right)\mathclose{}
> \stackrel{\text{def}}{=}\lim_{n\to \infty} a_{n}
> + \mathopen{}\left(\lim_{n\to \infty} b_{n}\right)\mathclose{} i
> \tag{13}$$

> **NOTE:**
>
> **Example 16 (Powers of the imaginary unit divided by** $n$) By [Example 1](#exm-imaginary-unit-powers), the terms $i^{n} / n$ start with
>
> $$i, \; -\tfrac{1}{2}, \; -\tfrac{1}{3}\,i, \; \tfrac{1}{4}, \; \tfrac{1}{5}\,i, \; \ldots
> \tag{14}$$
>
> The [real parts](#def-real-part) $0, -\tfrac{1}{2}, 0, \tfrac{1}{4}, 0, \ldots$ have [limit](algebra-polynomials.llms.md#def-sequence-limit) $0$, and so do the [imaginary parts](#def-imaginary-part) $1, 0, -\tfrac{1}{3}, 0, \tfrac{1}{5}, \ldots$. So the [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) has limit $0 + 0\,i= 0$.
>
> [Figure 3](#fig-complex-limit) draws the terms as [points](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) that turn around $0$ as they approach it.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > indexes_cl <- 1:12
> > powers_cl <- complex(real = 0, imaginary = 1)^indexes_cl
> > terms_cl <- powers_cl / indexes_cl
> > real_cl <- Re(terms_cl)
> > imaginary_cl <- Im(terms_cl)
> > path_cl <- tibble::tibble(re = real_cl, im = imaginary_cl)
> > limit_cl <- tibble::tibble(re = 0, im = 0)
> > path_cl <- labelled::set_variable_labels(
> >   path_cl,
> >   re = "real part", im = "imaginary part"
> > )
> > path_cl |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = re, y = im) +
> >   ggplot2::geom_path(colour = "#0072B2") +
> >   ggplot2::geom_point(colour = "#0072B2", size = 2) +
> >   ggplot2::geom_point(
> >     data = limit_cl, colour = "#D55E00", shape = 17, size = 3
> >   ) +
> >   ggplot2::coord_equal()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > indexes_cl = np.arange(1, 13)
> > terms_cl = 1j**indexes_cl / indexes_cl
> > fig, ax = plt.subplots(figsize=(4, 4), layout="constrained")
> > ax.plot(terms_cl.real, terms_cl.imag, marker="o", color="#0072B2")
> > ax.plot(0, 0, marker="^", markersize=9, color="#D55E00")
> > ax.set_aspect("equal")
> > ax.set_xlabel("real part")
> > ax.set_ylabel("imaginary part")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![The complex plane with twelve blue points joined by line segments, for n from 1 to 12. The path starts at i, goes left to -1/2, down to -i/3, right to 1/4, up to i/5, and keeps turning counterclockwise in smaller and smaller steps around a vermilion triangle at 0.](algebra-complex_files/figure-html/complex-limit-r-1.png)](algebra-complex_files/figure-html/complex-limit-r-1.png "Figure 3: The first twelve terms of i^{n} / n, joined in order. Each step turns a quarter of the way around 0 (the triangle) and moves closer to it.")
> >
> > ## Python
> >
> > [![The complex plane with twelve blue points joined by line segments, for n from 1 to 12. The path starts at i, goes left to -1/2, down to -i/3, right to 1/4, up to i/5, and keeps turning counterclockwise in smaller and smaller steps around a vermilion triangle at 0.](algebra-complex_files/figure-html/complex-limit-python-1.png)](algebra-complex_files/figure-html/complex-limit-python-1.png "Figure 3: The first twelve terms of i^{n} / n, joined in order. Each step turns a quarter of the way around 0 (the triangle) and moves closer to it.")
> >
> > Figure 3: The first twelve terms of $i^{n} / n$, joined in order. Each step turns a quarter of the way around $0$ (the triangle) and moves closer to it.

> **NOTE:**
>
> **Exercise 2 (Put an imaginary number into the exponential series)** For every [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $\theta$, the [exponential function](algebra-exponentials.llms.md#def-exponential-function) is the [sum](calculus-taylor-series.llms.md#exm-taylor-polynomial-exponential) $\sum_{k=0}^\infty \theta^{k} / k!$. Put the [imaginary unit](#def-imaginary-unit) $i$ in place of $\theta$.
>
> What do the terms $k= 0, \ldots, 4$ add up to?

> **NOTE:**
>
> *Solution 2*. $$\begin{aligned}
> &1 + i+ \frac{i^2}{2!} + \frac{i^3}{3!} + \frac{i^4}{4!}
> \\
> &= 1 + i- \frac{1}{2} - \frac{i}{6} + \frac{1}{24}
> && \text{(}\href{#exm-imaginary-unit-powers}{\text{Example~1}}\text{)}
> \\
> &= \mathopen{}\left(1 + \frac{1}{24} - \frac{1}{2}\right)\mathclose{} + \frac{5}{6}\,i
> && \text{(}\href{#thm-complex-arithmetic}{\text{Theorem~3}}\text{)}
> \\
> &\approx 0.542 + 0.833\,i
> && \text{(add)}
> \end{aligned}
> \tag{15}$$
>
> For comparison, ${\cos\mathopen{}\left(1\right)\mathclose{}} \approx 0.540$ and ${\sin\mathopen{}\left(1\right)\mathclose{}} \approx 0.841$.

> **NOTE:**
>
> *Remark 4* (Powers and partial sums of complex numbers). [Powers](algebra-basics.llms.md#def-power) and [partial sums](algebra-polynomials.llms.md#def-partial-sum) of [complex numbers](#def-complex-number) are defined as they are for [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). A power multiplies copies of one number, and a partial sum adds the first terms of a [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence).

> **NOTE:**
>
> **Definition 12 (Exponential of an imaginary number)** For a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $\theta$, the **exponential** of the imaginary number $i\theta$ is the [limit](#def-complex-limit) of the [partial sums](#rem-complex-partial-sums) of the terms $\mathopen{}\left(i\theta\right)\mathclose{}^{k} / k!$ [\[10\]](#ref-wikipedia_eulers_formula):
>
> $$\text{e}^{i\theta} \stackrel{\text{def}}{=}\lim_{n\to \infty} \sum_{k=0}^{n} \frac{\mathopen{}\left(i\theta\right)\mathclose{}^{k}}{k!}
> \tag{16}$$

> **NOTE:**
>
> **Example 17 (Partial sums of the exponential series at** $2\,i$) For $\theta= 2$, the [partial sums](algebra-polynomials.llms.md#def-partial-sum) in [Equation 16](#eq-imaginary-exponential) start with
>
> $$1, \; 1 + 2\,i, \; -1 + 2\,i, \; -1 + \tfrac{2}{3}\,i, \; -\tfrac{1}{3} + \tfrac{2}{3}\,i, \; \ldots
> \tag{17}$$
>
> [Figure 4](#fig-imaginary-exponential) draws them as [points](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) of the plane, with the [real part](#def-real-part) on the horizontal axis and the [imaginary part](#def-imaginary-part) on the vertical axis.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > terms_ie <- 0:7
> > powers_ie <- complex(real = 0, imaginary = 2)^terms_ie
> > series_ie <- powers_ie / factorial(terms_ie)
> > sums_ie <- cumsum(series_ie)
> > real_ie <- Re(sums_ie)
> > imaginary_ie <- Im(sums_ie)
> > path_ie <- tibble::tibble(re = real_ie, im = imaginary_ie)
> > turn_ie <- seq(0, 2 * pi, length.out = 201)
> > circle_ie <- tibble::tibble(turn = turn_ie)
> > circle_ie <- dplyr::mutate(circle_ie, re = cos(turn), im = sin(turn))
> > limit_ie <- tibble::tibble(turn = 2)
> > limit_ie <- dplyr::mutate(limit_ie, re = cos(turn), im = sin(turn))
> > # ggplot2 takes the axis titles from the first curve drawn, the circle
> > circle_ie <- labelled::set_variable_labels(
> >   circle_ie,
> >   re = "real part", im = "imaginary part"
> > )
> > path_ie |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = re, y = im) +
> >   ggplot2::geom_path(data = circle_ie, colour = "grey50") +
> >   ggplot2::geom_path(colour = "#0072B2") +
> >   ggplot2::geom_point(colour = "#0072B2", size = 2) +
> >   ggplot2::geom_point(
> >     data = limit_ie, colour = "#D55E00", shape = 17, size = 3
> >   ) +
> >   ggplot2::coord_equal()
> > ```
> >
> > Show code
> >
> > ``` python
> > import math
> >
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > sums_ie = np.cumsum([(2j)**k / math.factorial(k) for k in range(8)])
> > limit_ie = np.exp(2j)
> > turn_ie = np.linspace(0, 2 * np.pi, 201)
> > circle_ie = np.exp(1j * turn_ie)
> > fig, ax = plt.subplots(figsize=(4.5, 4.5), layout="constrained")
> > ax.plot(circle_ie.real, circle_ie.imag, color="grey")
> > ax.plot(sums_ie.real, sums_ie.imag, marker="o", color="#0072B2")
> > ax.plot(limit_ie.real, limit_ie.imag, marker="^", markersize=9, color="#D55E00")
> > ax.set_aspect("equal")
> > ax.set_xlabel("real part")
> > ax.set_ylabel("imaginary part")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![The complex plane with the unit circle as a gray curve. Eight blue points joined by line segments show the partial sums, starting at 1. The path goes up to 1 + 2i, left to -1 + 2i, down to -1 + 0.67i, and right to -0.33 + 0.67i, and then turns in smaller and smaller steps around a vermilion triangle on the circle at about -0.42 + 0.91i.](algebra-complex_files/figure-html/imaginary-exponential-r-3.png)](algebra-complex_files/figure-html/imaginary-exponential-r-3.png "Figure 4: The partial sums for the exponential of 2\,i, with n= 0, \ldots, 7, joined in order. They approach the triangle at {\cos\mathopen{}\left(2\right)\mathclose{}} + i\, {\sin\mathopen{}\left(2\right)\mathclose{}} \approx -0.416 + 0.909\,i, which is on the unit circle.")
> >
> > ## Python
> >
> > [![The complex plane with the unit circle as a gray curve. Eight blue points joined by line segments show the partial sums, starting at 1. The path goes up to 1 + 2i, left to -1 + 2i, down to -1 + 0.67i, and right to -0.33 + 0.67i, and then turns in smaller and smaller steps around a vermilion triangle on the circle at about -0.42 + 0.91i.](algebra-complex_files/figure-html/imaginary-exponential-python-1.png)](algebra-complex_files/figure-html/imaginary-exponential-python-1.png "Figure 4: The partial sums for the exponential of 2\,i, with n= 0, \ldots, 7, joined in order. They approach the triangle at {\cos\mathopen{}\left(2\right)\mathclose{}} + i\, {\sin\mathopen{}\left(2\right)\mathclose{}} \approx -0.416 + 0.909\,i, which is on the unit circle.")
> >
> > Figure 4: The [partial sums](algebra-polynomials.llms.md#def-partial-sum) for the [exponential](#def-imaginary-exponential) of $2\,i$, with $n= 0, \ldots, 7$, joined in order. They approach the triangle at ${\cos\mathopen{}\left(2\right)\mathclose{}} + i\, {\sin\mathopen{}\left(2\right)\mathclose{}} \approx -0.416 + 0.909\,i$, which is on the [unit circle](algebra-trigonometry.llms.md#def-unit-circle).

> **NOTE:**
>
> **Theorem 7 (Euler’s formula: the exponential of** $i\theta$ is a point of the unit circle) For every [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $\theta$, the [exponential](#def-imaginary-exponential) of $i\theta$ is a [complex number](#def-complex-number). Its [real part](#def-real-part) is the [cosine](algebra-trigonometry.llms.md#def-cosine-sine) of $\theta$, and its [imaginary part](#def-imaginary-part) is the [sine](algebra-trigonometry.llms.md#def-sine) of $\theta$ [\[10\]](#ref-wikipedia_eulers_formula):
>
> $$\text{e}^{i\theta} = {\cos\mathopen{}\left(\theta\right)\mathclose{}} + i\, {\sin\mathopen{}\left(\theta\right)\mathclose{}}
> \tag{18}$$

> **NOTE:**
>
> *Proof*. The [powers](algebra-basics.llms.md#def-power) of $i$ are $i^{2j} = \mathopen{}\left(-1\right)\mathclose{}^{j}$ and $i^{2j+1} = \mathopen{}\left(-1\right)\mathclose{}^{j} i$ ([Example 1](#exm-imaginary-unit-powers)). Split the [partial sum](algebra-polynomials.llms.md#def-partial-sum) with terms $k= 0, \ldots, 2m+ 1$ into even and odd terms:
>
> $$\begin{aligned}
> &\sum_{k=0}^{2m+1} \frac{\mathopen{}\left(i\theta\right)\mathclose{}^{k}}{k!}
> \\
> &= \sum_{j=0}^{m} \frac{i^{2j} \theta^{2j}}{\mathopen{}\left(2j\right)\mathclose{}!}
> + \sum_{j=0}^{m} \frac{i^{2j+1} \theta^{2j+1}}{\mathopen{}\left(2j+1\right)\mathclose{}!}
> && \text{(even and odd } k\text{)}
> \\
> &= \sum_{j=0}^{m} \frac{\mathopen{}\left(-1\right)\mathclose{}^{j} \theta^{2j}}{\mathopen{}\left(2j\right)\mathclose{}!}
> + i\sum_{j=0}^{m} \frac{\mathopen{}\left(-1\right)\mathclose{}^{j} \theta^{2j+1}}{\mathopen{}\left(2j+1\right)\mathclose{}!}
> && \text{(powers of } i\text{)}
> \end{aligned}
> \tag{19}$$
>
> As $m$ grows, the [real part](#def-real-part) approaches ${\cos\mathopen{}\left(\theta\right)\mathclose{}}$, because it is a partial sum of the [Taylor series of the cosine](calculus-taylor-series.llms.md#exm-taylor-polynomial-cosine). The [imaginary part](#def-imaginary-part) approaches ${\sin\mathopen{}\left(\theta\right)\mathclose{}}$, because it is a partial sum of the [Taylor series of the sine](calculus-taylor-series.llms.md#exm-taylor-polynomial-sine).
>
> The partial sum that ends at $k= 2m$ lacks only the last term of this one, whose [absolute value](#def-complex-modulus) $\mathopen{}\left|\theta\right|\mathclose{}^{2m+1} / \mathopen{}\left(2m+1\right)\mathclose{}!$ approaches $0$. So the partial sums that end at an even $k$ and those that end at an odd $k$ have the same [limit](#def-complex-limit), ${\cos\mathopen{}\left(\theta\right)\mathclose{}} + i\, {\sin\mathopen{}\left(\theta\right)\mathclose{}}$. Every partial sum is of one of these two kinds, so this limit is the limit of all of them, and [Equation 18](#eq-euler-formula) follows from [Definition 12](#def-imaginary-exponential).

> **NOTE:**
>
> **Example 18 (A quarter turn and an eighth of a turn)** $$\begin{aligned}
> \text{e}^{i\pi/2}
> &= {\cos\mathopen{}\left(\pi/2\right)\mathclose{}} + i\, {\sin\mathopen{}\left(\pi/2\right)\mathclose{}}
> && \text{(}\href{#thm-euler-formula}{\text{Theorem~7}}\text{)}
> \\
> &= 0 + i\cdot 1
> && \text{(a quarter turn reaches } (0, 1) \text{)}
> \\
> &= i
> && \text{(add)}
> \end{aligned}
> \tag{20}$$
>
> An [angle](algebra-trigonometry.llms.md#def-angle-unit-circle) of $\pi/4$ has [cosine](algebra-trigonometry.llms.md#def-cosine-sine) and [sine](algebra-trigonometry.llms.md#def-sine) $1/\sqrt{2}$, so $\text{e}^{i\pi/4} = \tfrac{1}{\sqrt{2}} + \tfrac{1}{\sqrt{2}}\,i$. [Figure 5](#fig-euler-formula) shows both numbers on the [unit circle](algebra-trigonometry.llms.md#def-unit-circle).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > angles_ef <- pi * c(0, 1 / 4, 1 / 2, 1)
> > labels_ef <- c("0", "pi/4", "pi/2", "pi")
> > points_ef <- tibble::tibble(turn = angles_ef, label = labels_ef)
> > points_ef <- dplyr::mutate(points_ef, re = cos(turn), im = sin(turn))
> > turn_ef <- seq(0, 2 * pi, length.out = 201)
> > circle_ef <- tibble::tibble(turn = turn_ef)
> > circle_ef <- dplyr::mutate(circle_ef, re = cos(turn), im = sin(turn))
> > # ggplot2 takes the axis titles from the first curve drawn, the circle
> > circle_ef <- labelled::set_variable_labels(
> >   circle_ef,
> >   re = "real part", im = "imaginary part"
> > )
> > label_ef <- ggplot2::aes(x = 1.2 * re, y = 1.2 * im, label = label)
> > points_ef |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = re, y = im) +
> >   ggplot2::geom_path(data = circle_ef, colour = "grey50") +
> >   ggplot2::geom_point(colour = "#0072B2", size = 3) +
> >   ggplot2::geom_text(label_ef, parse = TRUE) +
> >   ggplot2::coord_equal()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > angles_ef = np.pi * np.array([0, 1 / 4, 1 / 2, 1])
> > labels_ef = ["0", "\u03c0/4", "\u03c0/2", "\u03c0"]
> > points_ef = np.exp(1j * angles_ef)
> > turn_ef = np.linspace(0, 2 * np.pi, 201)
> > circle_ef = np.exp(1j * turn_ef)
> > fig, ax = plt.subplots(figsize=(4, 4), layout="constrained")
> > ax.plot(circle_ef.real, circle_ef.imag, color="grey")
> > ax.plot(points_ef.real, points_ef.imag, "o", color="#0072B2")
> > for point, label in zip(1.2 * points_ef, labels_ef):
> >     ax.text(point.real, point.imag, label,
> >             ha="center", va="center")
> > ax.set_xlim(-1.4, 1.4)
> > #> (-1.4, 1.4)
> > ax.set_ylim(-1.4, 1.4)
> > #> (-1.4, 1.4)
> > ax.set_aspect("equal")
> > ax.set_xlabel("real part")
> > ax.set_ylabel("imaginary part")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![The complex plane with the unit circle as a gray curve. Four labeled points on it go counterclockwise from the right: angle 0 at 1, angle pi/4 at about 0.71 + 0.71i, angle pi/2 at i, and angle pi at -1.](algebra-complex_files/figure-html/euler-formula-r-3.png)](algebra-complex_files/figure-html/euler-formula-r-3.png "Figure 5: The numbers \text{e}^{i\theta} for four angles \theta, each labeled with its angle. All four are on the unit circle, at a distance \theta along it from 1.")
> >
> > ## Python
> >
> > [![The complex plane with the unit circle as a gray curve. Four labeled points on it go counterclockwise from the right: angle 0 at 1, angle pi/4 at about 0.71 + 0.71i, angle pi/2 at i, and angle pi at -1.](algebra-complex_files/figure-html/euler-formula-python-1.png)](algebra-complex_files/figure-html/euler-formula-python-1.png "Figure 5: The numbers \text{e}^{i\theta} for four angles \theta, each labeled with its angle. All four are on the unit circle, at a distance \theta along it from 1.")
> >
> > Figure 5: The numbers $\text{e}^{i\theta}$ for four [angles](algebra-trigonometry.llms.md#def-angle-unit-circle) $\theta$, each labeled with its angle. All four are on the [unit circle](algebra-trigonometry.llms.md#def-unit-circle), at a distance $\theta$ along it from $1$.

> **NOTE:**
>
> **Exercise 3 (A half turn and a full turn)** What does [Theorem 7](#thm-euler-formula) give for $\text{e}^{i\pi}$ and $\text{e}^{2\pi i}$?

> **NOTE:**
>
> *Solution 3*. A half turn from $(1, 0)$ around the [unit circle](algebra-trigonometry.llms.md#def-unit-circle) ends at $(-1, 0)$ ([Figure 5](#fig-euler-formula)):
>
> $$\begin{aligned}
> \text{e}^{i\pi}
> &= {\cos\mathopen{}\left(\pi\right)\mathclose{}} + i\, {\sin\mathopen{}\left(\pi\right)\mathclose{}}
> && \text{(}\href{#thm-euler-formula}{\text{Theorem~7}}\text{)}
> \\
> &= -1 + i\cdot 0
> && \text{(a half turn reaches } (-1, 0) \text{)}
> \\
> &= -1
> && \text{(add)}
> \end{aligned}
> \tag{21}$$
>
> A full turn ends where it started, at $(1, 0)$, so $\text{e}^{2\pi i} = 1 + i\cdot 0 = 1$.

> **NOTE:**
>
> **Corollary 2 (Euler’s identity: the exponential of** $i\pi$ is $-1$) The [exponential](#def-imaginary-exponential) of $i\pi$, plus one, is zero [\[11\]](#ref-wikipedia_eulers_identity):
>
> $$\text{e}^{i\pi} + 1 = 0
> \tag{22}$$

> **NOTE:**
>
> *Proof*. By [Theorem 7](#thm-euler-formula), $\text{e}^{i\pi} = {\cos\mathopen{}\left(\pi\right)\mathclose{}} + i\, {\sin\mathopen{}\left(\pi\right)\mathclose{}} = -1$. Add $1$ to both sides.

> **NOTE:**
>
> **Exercise 4 (Write** $1 + i$ with an exponential) For which [angle](algebra-trigonometry.llms.md#def-angle-unit-circle) $\theta$ is $1 + i= \sqrt{2} \, \text{e}^{i\theta}$?

> **NOTE:**
>
> *Solution 4*. The [absolute value](#def-complex-modulus) of $1 + i$ is $\sqrt{1^2 + 1^2} = \sqrt{2}$. Factor it out:
>
> $$\begin{aligned}
> 1 + i
> &= \sqrt{2} \mathopen{}\left(\frac{1}{\sqrt{2}} + \frac{1}{\sqrt{2}}\,i\right)\mathclose{}
> && \text{(factor out } \sqrt{2} \text{)}
> \\
> &= \sqrt{2} \, \text{e}^{i\pi/4}
> && \text{(}\href{#exm-euler-formula}{\text{Example~18}}\text{)}
> \end{aligned}
> \tag{23}$$
>
> So $\theta= \pi/4$.

> **NOTE:**
>
> **Definition 13 (Polar form)**
>
> A **polar form** of a nonzero [complex number](#def-complex-number) is its [absolute value](#def-complex-modulus) times the [exponential of an imaginary number](#def-imaginary-exponential) [\[3\]](#ref-wikipedia_complex_number). In symbols, for some [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $\theta$:
>
> $$z= \mathopen{}\left|z\right|\mathclose{} \, \text{e}^{i\theta}
> \tag{24}$$

> **NOTE:**
>
> **Example 19 (Polar form of** $3 + 4\,i$) By [Example 8](#exm-complex-modulus), $\mathopen{}\left|3 + 4\,i\right|\mathclose{} = 5$. Dividing by $5$ gives $0.6 + 0.8\,i$, and the [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $(0.6, 0.8)$ is on the [unit circle](algebra-trigonometry.llms.md#def-unit-circle). The [angle](algebra-trigonometry.llms.md#def-angle-unit-circle) from $(1, 0)$ to it is $\theta\approx 0.927$, because ${\cos\mathopen{}\left(0.927\right)\mathclose{}} \approx 0.6$ and ${\sin\mathopen{}\left(0.927\right)\mathclose{}} \approx 0.8$. So:
>
> $$3 + 4\,i\approx 5 \, \text{e}^{0.927\,i}
> \tag{25}$$
>
> [Figure 6](#fig-polar-form) shows both factors: how long the arrow is, and the place where it crosses the unit circle.
>
> Adding a full turn, $2\pi$, to the angle gives another [polar form](#def-polar-form) of the same number.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > angle_pf <- atan2(4, 3)
> > turn_pf <- seq(0, 2 * pi, length.out = 201)
> > circle_pf <- tibble::tibble(turn = turn_pf)
> > circle_pf <- dplyr::mutate(circle_pf, re = cos(turn), im = sin(turn))
> > sweep_pf <- seq(0, angle_pf, length.out = 51)
> > arc_pf <- tibble::tibble(turn = sweep_pf)
> > arc_pf <- dplyr::mutate(arc_pf, re = 2 * cos(turn), im = 2 * sin(turn))
> > arrow_pf <- tibble::tribble(~re, ~im, 0, 0, 3, 4)
> > unit_pf <- tibble::tibble(re = 0.6, im = 0.8)
> > # ggplot2 takes the axis titles from the first curve drawn, the circle
> > circle_pf <- labelled::set_variable_labels(
> >   circle_pf,
> >   re = "real part", im = "imaginary part"
> > )
> > head_length_pf <- ggplot2::unit(0.3, "cm")
> > head_pf <- ggplot2::arrow(length = head_length_pf)
> > arrow_pf |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = re, y = im) +
> >   ggplot2::geom_hline(yintercept = 0, colour = "grey70") +
> >   ggplot2::geom_vline(xintercept = 0, colour = "grey70") +
> >   ggplot2::geom_path(data = circle_pf, colour = "grey50") +
> >   ggplot2::geom_path(data = arc_pf, colour = "black") +
> >   ggplot2::geom_path(arrow = head_pf, colour = "#0072B2", linewidth = 1) +
> >   ggplot2::geom_point(data = unit_pf, colour = "#D55E00", size = 3) +
> >   ggplot2::coord_equal()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > turn_pf = np.linspace(0, 2 * np.pi, 201)
> > circle_pf = np.exp(1j * turn_pf)
> > angle_pf = np.arctan2(4, 3)
> > sweep_pf = np.linspace(0, angle_pf, 51)
> > arc_pf = 2 * np.exp(1j * sweep_pf)
> > fig, ax = plt.subplots(figsize=(4, 4.5), layout="constrained")
> > ax.axhline(0, color="lightgrey")
> > ax.axvline(0, color="lightgrey")
> > ax.plot(circle_pf.real, circle_pf.imag, color="grey")
> > ax.plot(arc_pf.real, arc_pf.imag, color="black")
> > ax.annotate("", xy=(3, 4), xytext=(0, 0),
> >             arrowprops={"arrowstyle": "->", "color": "#0072B2", "lw": 2})
> > ax.plot(0.6, 0.8, marker="o", markersize=8, color="#D55E00")
> > ax.set_xlim(-1.2, 3.3)
> > #> (-1.2, 3.3)
> > ax.set_ylim(-1.2, 4.3)
> > #> (-1.2, 4.3)
> > ax.set_aspect("equal")
> > ax.set_xlabel("real part")
> > ax.set_ylabel("imaginary part")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![The complex plane with the unit circle as a gray curve around 0. A blue arrow goes from 0 to the point 3 + 4i. It crosses the circle at a vermilion point, at 0.6 + 0.8i. A black arc from the horizontal axis to the arrow marks the angle, a little more than 53 degrees.](algebra-complex_files/figure-html/polar-form-r-3.png)](algebra-complex_files/figure-html/polar-form-r-3.png "Figure 6: The number 3 + 4\,i (tip of the arrow) in polar form. The arrow is as long as the absolute value, 5, the black arc marks the angle \theta\approx 0.927, and the point where the arrow crosses the unit circle is \text{e}^{i\theta} = 0.6 + 0.8\,i.")
> >
> > ## Python
> >
> > [![The complex plane with the unit circle as a gray curve around 0. A blue arrow goes from 0 to the point 3 + 4i. It crosses the circle at a vermilion point, at 0.6 + 0.8i. A black arc from the horizontal axis to the arrow marks the angle, a little more than 53 degrees.](algebra-complex_files/figure-html/polar-form-python-1.png)](algebra-complex_files/figure-html/polar-form-python-1.png "Figure 6: The number 3 + 4\,i (tip of the arrow) in polar form. The arrow is as long as the absolute value, 5, the black arc marks the angle \theta\approx 0.927, and the point where the arrow crosses the unit circle is \text{e}^{i\theta} = 0.6 + 0.8\,i.")
> >
> > Figure 6: The number $3 + 4\,i$ (tip of the arrow) in [polar form](#def-polar-form). The arrow is as long as the [absolute value](#def-complex-modulus), $5$, the black arc marks the [angle](algebra-trigonometry.llms.md#def-angle-unit-circle) $\theta\approx 0.927$, and the [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) where the arrow crosses the [unit circle](algebra-trigonometry.llms.md#def-unit-circle) is $\text{e}^{i\theta} = 0.6 + 0.8\,i$.

> **NOTE:**
>
> **Theorem 8 (Every nonzero complex number has a polar form)** For every nonzero [complex number](#def-complex-number) $z$, there is a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $\theta$ with
>
> $$z= \mathopen{}\left|z\right|\mathclose{} \, \text{e}^{i\theta}
> \tag{26}$$

> **NOTE:**
>
> *Proof*. Let $a$ and $b$ be the [real part](#def-real-part) and the [imaginary part](#def-imaginary-part) of $z$. The [point](https://morrison-lab.github.io/lads/linear-algebra-vectors.html#def-real-coordinate-space) $\mathopen{}\left(a/ \mathopen{}\left|z\right|\mathclose{}, b/ \mathopen{}\left|z\right|\mathclose{}\right)\mathclose{}$ is on the [unit circle](algebra-trigonometry.llms.md#def-unit-circle):
>
> $$\begin{aligned}
> \mathopen{}\left(\frac{a}{\mathopen{}\left|z\right|\mathclose{}}\right)\mathclose{}^2 + \mathopen{}\left(\frac{b}{\mathopen{}\left|z\right|\mathclose{}}\right)\mathclose{}^2
> &= \frac{a^2 + b^2}{\mathopen{}\left|z\right|\mathclose{}^2}
> && \text{(add the fractions)}
> \\
> &= 1
> && \text{(}\href{#def-complex-modulus}{\text{Definition~7}}\text{)}
> \end{aligned}
> \tag{27}$$
>
> Let $\theta$ be the counterclockwise distance along the unit circle from $(1, 0)$ to that point. Then ${\cos\mathopen{}\left(\theta\right)\mathclose{}} = a/ \mathopen{}\left|z\right|\mathclose{}$ and ${\sin\mathopen{}\left(\theta\right)\mathclose{}} = b/ \mathopen{}\left|z\right|\mathclose{}$, by the definitions of the [cosine](algebra-trigonometry.llms.md#def-cosine-sine) and the [sine](algebra-trigonometry.llms.md#def-sine). So:
>
> $$\begin{aligned}
> \mathopen{}\left|z\right|\mathclose{} \, \text{e}^{i\theta}
> &= \mathopen{}\left|z\right|\mathclose{} \mathopen{}\left({\cos\mathopen{}\left(\theta\right)\mathclose{}} + i\, {\sin\mathopen{}\left(\theta\right)\mathclose{}}\right)\mathclose{}
> && \text{(}\href{#thm-euler-formula}{\text{Theorem~7}}\text{)}
> \\
> &= a+ b\,i
> && \text{(substitute and multiply)}
> \\
> &= z
> && \text{(definitions of } a\text{ and } b\text{)}
> \end{aligned}
> \tag{28}$$

> **NOTE:**
>
> **Example 20 (Polar form of a negative number)** Take $z= -2$. Its [absolute value](#def-complex-modulus) is $2$, and its [polar form](#def-polar-form) uses [Corollary 2](#cor-euler-identity):
>
> $$\begin{aligned}
> -2
> &= 2 \cdot\mathopen{}\left(-1\right)\mathclose{}
> && \text{(factor out } 2 \text{)}
> \\
> &= 2 \, \text{e}^{i\pi}
> && \text{(}\href{#cor-euler-identity}{\text{Corollary~2}}\text{)}
> \end{aligned}
> \tag{29}$$

> **NOTE:**
>
> **Example 21 (The ten-year cycle of the lynx)** The [`lynx`](https://stat.ethz.ch/R-manual/R-devel/library/datasets/html/lynx.html) data in R give the number of lynx trapped in Canada in each year from 1821 to 1934. [Figure 7](#fig-lynx-series) shows a high about every ten years.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > lynx_series <- tibble::tibble(
> >   year = lynx_year,
> >   trapped = lynx_count
> > )
> > lynx_series <- labelled::set_variable_labels(
> >   lynx_series,
> >   year = "Year",
> >   trapped = "Lynx trapped"
> > )
> > # One vertical line every ten years, to compare with the highs
> > tens <- seq(1820, 1930, by = 10)
> >
> > lynx_series |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = year,
> >     y = trapped
> >   ) +
> >   ggplot2::geom_line(colour = "#0072B2") +
> >   ggplot2::scale_x_continuous(
> >     breaks = tens, # check-unexplained-choices: allow
> >     minor_breaks = NULL
> >   )
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > # R's lynx data: the number trapped in each year from 1821
> > lynx_trapped = [
> >     269, 321, 585, 871, 1475, 2821, 3928, 5943, 4950, 2577, 523,
> >     98, 184, 279, 409, 2285, 2685, 3409, 1824, 409, 151, 45, 68,
> >     213, 546, 1033, 2129, 2536, 957, 361, 377, 225, 360, 731,
> >     1638, 2725, 2871, 2119, 684, 299, 236, 245, 552, 1623, 3311,
> >     6721, 4254, 687, 255, 473, 358, 784, 1594, 1676, 2251, 1426,
> >     756, 299, 201, 229, 469, 736, 2042, 2811, 4431, 2511, 389,
> >     73, 39, 49, 59, 188, 377, 1292, 4031, 3495, 587, 105, 153,
> >     387, 758, 1307, 3465, 6991, 6313, 3794, 1836, 345, 382, 808,
> >     1388, 2713, 3800, 3091, 2985, 3790, 674, 81, 80, 108, 229,
> >     399, 1132, 2432, 3574, 2935, 1537, 529, 485, 662, 1000, 1590,
> >     2657, 3396,
> > ]
> > lynx_total = len(lynx_trapped)
> > lynx_years = 1821 + np.arange(lynx_total)
> > # One vertical line every ten years, to compare with the highs
> > tens = np.arange(1820, 1931, 10)
> >
> > fig, ax = plt.subplots(figsize=(6, 3.5), layout="constrained")
> > lynx_line = ax.plot(lynx_years, lynx_trapped, color="#0072B2")
> > tick_marks = ax.set_xticks(tens)
> > ax.grid(axis="x", color="lightgrey")
> > x_title = ax.set_xlabel("Year")
> > y_title = ax.set_ylabel("Lynx trapped")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![A jagged line of the number of lynx trapped in each year from 1821 to 1934. The number rises to a high and falls back below 1000 about every ten years. The highs range from about 2300 to about 7000 lynx.](algebra-complex_files/figure-html/lynx-series-r-1.png)](algebra-complex_files/figure-html/lynx-series-r-1.png "Figure 7: The number of lynx trapped in Canada in each year from 1821 to 1934. The vertical lines are ten years apart.")
> >
> > ## Python
> >
> > [![A jagged line of the number of lynx trapped in each year from 1821 to 1934. The number rises to a high and falls back below 1000 about every ten years. The highs range from about 2300 to about 7000 lynx.](algebra-complex_files/figure-html/lynx-series-python-1.png)](algebra-complex_files/figure-html/lynx-series-python-1.png "Figure 7: The number of lynx trapped in Canada in each year from 1821 to 1934. The vertical lines are ten years apart.")
> >
> > Figure 7: The number of lynx trapped in Canada in each year from 1821 to 1934. The vertical lines are ten years apart.
>
> For the year $t$, let $d_t$ be the base-ten [logarithm](algebra-exponentials.llms.md#def-logarithm) of the number trapped, minus the average of these logarithms over all the years. R’s [`lm()`](https://rdrr.io/r/stats/lm.html) function predicts $d_t$ from the two years before it. It picks the two [coefficients](algebra-polynomials.llms.md#def-polynomial-coefficient) that make the [sum](algebra-sums.llms.md#def-summation) of the [squares](algebra-basics.llms.md#def-square) of the misses smallest. With rounded coefficients, the prediction is
>
> $$1.38 \, d_{t-1} - 0.75 \, d_{t-2}.
> \tag{30}$$
>
> Suppose that every year follows this rule exactly. The [powers](algebra-basics.llms.md#def-power) $r^t$ of a nonzero [complex number](#def-complex-number) $r$ follow it when
>
> $$r^t = 1.38 \, r^{t-1} - 0.75 \, r^{t-2}.
> \tag{31}$$
>
> Divide both sides by $r^{t-2}$ and move every term to the left:
>
> $$r^2 - 1.38 \, r+ 0.75 = 0.
> \tag{32}$$
>
> So $r$ is a [root](#def-polynomial-root) of the [complex polynomial](#def-complex-polynomial) $z^2 - 1.38 z+ 0.75$. [Complete the square](algebra-polynomials.llms.md#def-completing-the-square) to find it:
>
> $$\mathopen{}\left(r- 0.69\right)\mathclose{}^2 = -0.2739.
> \tag{33}$$
>
> The two roots are $0.69 + 0.523 \, i$ and its [complex conjugate](#def-complex-conjugate), rounded to three decimals. Let $r$ be the first one. Its [absolute value](#def-complex-modulus) is
>
> $$\begin{aligned}
> \mathopen{}\left|r\right|\mathclose{}
> &= \sqrt{0.69^2 + 0.2739}
> && \text{(}\href{#def-complex-modulus}{\text{Definition~7}}\text{)}
> \\
> &= \sqrt{0.75}
> && \text{(add)}
> \\
> &\approx 0.866.
> && \text{(compute)}
> \end{aligned}
> \tag{34}$$
>
> The [angle](algebra-trigonometry.llms.md#def-angle-unit-circle) $\theta$ of its [polar form](#def-polar-form) has a positive [sine](algebra-trigonometry.llms.md#def-sine). Its [cosine](algebra-trigonometry.llms.md#def-cosine-sine) is $0.69 / \mathopen{}\left|r\right|\mathclose{} \approx 0.797$, so $\theta\approx 0.649$. The polar form of $r$ is then, with rounded numbers,
>
> $$r\approx 0.866 \, \text{e}^{0.649 \, i}.
> \tag{35}$$
>
> [Figure 8](#fig-lynx-powers) draws the powers from $r^0 = 1$ to $r^{10} \approx 0.23 + 0.05 \, i$. They go around $0$ once in about ten years and move closer to it each year.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > exponents <- 0:10
> > powers <- lynx_root^exponents
> > spiral <- tibble::tibble(
> >   exponent = exponents,
> >   power = powers
> > )
> > spiral <- spiral |>
> >   dplyr::mutate(
> >     real_part = Re(power),
> >     imaginary_part = Im(power)
> >   )
> > spiral <- labelled::set_variable_labels(
> >   spiral,
> >   real_part = "Real part",
> >   imaginary_part = "Imaginary part"
> > )
> >
> > spiral |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = real_part,
> >     y = imaginary_part
> >   ) +
> >   ggplot2::geom_hline(
> >     yintercept = 0,
> >     colour = "grey60"
> >   ) +
> >   ggplot2::geom_vline(
> >     xintercept = 0,
> >     colour = "grey60"
> >   ) +
> >   ggplot2::geom_path(colour = "#0072B2") +
> >   ggplot2::geom_point(
> >     colour = "#0072B2",
> >     size = 2
> >   ) +
> >   ggplot2::geom_text(
> >     ggplot2::aes(label = exponent),
> >     nudge_x = 0.05,
> >     nudge_y = 0.04
> >   ) +
> >   ggplot2::coord_equal()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > # 0.69 is half of 1.38, and the powers use the root before rounding
> > half_last = 1.38 / 2
> > root_imaginary = np.sqrt(0.75 - half_last**2)
> > lynx_root = half_last + 1j * root_imaginary
> > exponents = np.arange(11)
> > powers = lynx_root**exponents
> >
> > fig, ax = plt.subplots(figsize=(5, 4.5), layout="constrained")
> > ax.axhline(0, color="darkgrey", linewidth=1)
> > ax.axvline(0, color="darkgrey", linewidth=1)
> > spiral = ax.plot(powers.real, powers.imag, marker="o", color="#0072B2")
> > for exponent in exponents:
> >     label_x = powers.real[exponent] + 0.03
> >     label_y = powers.imag[exponent] + 0.03
> >     number = ax.text(label_x, label_y, f"{exponent}")
> > ax.set_aspect("equal")
> > x_title = ax.set_xlabel("Real part")
> > y_title = ax.set_ylabel("Imaginary part")
> > plt.show()
> > ```
> >
> > ## R
> >
> > [![Eleven points of the complex plane, joined in order and numbered 0 to 10. They start at 1 on the horizontal axis and spiral counterclockwise around 0, closer to it each time. Point 10 has gone around once and lies a little above the horizontal axis, at about 0.23 on that axis.](algebra-complex_files/figure-html/lynx-powers-r-1.png)](algebra-complex_files/figure-html/lynx-powers-r-1.png "Figure 8: The powers r^0, r^1, \ldots, r^{10} of the root r, numbered by their exponents.")
> >
> > ## Python
> >
> > [![Eleven points of the complex plane, joined in order and numbered 0 to 10. They start at 1 on the horizontal axis and spiral counterclockwise around 0, closer to it each time. Point 10 has gone around once and lies a little above the horizontal axis, at about 0.23 on that axis.](algebra-complex_files/figure-html/lynx-powers-python-1.png)](algebra-complex_files/figure-html/lynx-powers-python-1.png "Figure 8: The powers r^0, r^1, \ldots, r^{10} of the root r, numbered by their exponents.")
> >
> > Figure 8: The [powers](algebra-basics.llms.md#def-power) $r^0, r^1, \ldots, r^{10}$ of the [root](#def-polynomial-root) $r$, numbered by their [exponents](algebra-basics.llms.md#def-power-exponent).
>
> The [real parts](#def-real-part) of the powers follow [Equation 30](#eq-lynx-rule) too, because its coefficients are [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers). So the rule by itself gives highs about ten years apart, and each high is smaller than the one before. The lynx of [Figure 7](#fig-lynx-series) do not follow the rule exactly, and their highs do not die out.

# Definitions on this page

- [Definition 1 (Imaginary unit)](#def-imaginary-unit)
- [Definition 2 (Complex number)](#def-complex-number)
- [Definition 3 (Real part)](#def-real-part)
- [Definition 4 (Imaginary part)](#def-imaginary-part)
- [Definition 5 (Equal complex numbers)](#def-complex-equality)
- [Definition 6 (Complex conjugate)](#def-complex-conjugate)
- [Definition 7 (Absolute value of a complex number, modulus)](#def-complex-modulus)
- [Definition 8 (Complex polynomial)](#def-complex-polynomial)
- [Definition 9 (Root of a polynomial)](#def-polynomial-root)
- [Definition 10 (Multiplicity of a root)](#def-root-multiplicity)
- [Definition 11 (Limit of a sequence of complex numbers)](#def-complex-limit)
- [Definition 12 (Exponential of an imaginary number)](#def-imaginary-exponential)
- [Definition 13 (Polar form)](#def-polar-form)

Back to top

## References

\[1\]

Wikipedia contributors, “Imaginary unit — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Imaginary_unit>

\[2\]

S. Axler, *Linear algebra done right*, 4th ed. in Undergraduate texts in mathematics. Springer, 2024. doi: [10.1007/978-3-031-41026-0](https://doi.org/10.1007/978-3-031-41026-0).

\[3\]

Wikipedia contributors, “Complex number — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Complex_number>

\[4\]

Wikipedia contributors, “Complex conjugate — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Complex_conjugate>

\[5\]

Wikipedia contributors, “Polynomial — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Complex_polynomial>

\[6\]

Wiktionary contributors, “Root — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/root>

\[7\]

Wikipedia contributors, “Multiplicity (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Multiplicity_(mathematics)>

\[8\]

Wiktionary contributors, “Multiplicity — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/multiplicity>

\[9\]

Wikipedia contributors, “Limit of a sequence — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Limit_of_a_sequence>

\[10\]

Wikipedia contributors, “Euler’s formula — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Euler%27s_formula>

\[11\]

Wikipedia contributors, “Euler’s identity — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Euler%27s_identity>
