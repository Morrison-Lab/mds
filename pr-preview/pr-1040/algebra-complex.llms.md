# Complex Numbers

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-22 04:52:22 (PST)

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

Axler [\[2\]](#ref-axler2024linear), Definition 1.1, p. 2 makes this idea rigorous: it defines a complex number as an ordered pair $(a, b)$ of real numbers, written $a + bi$, defines addition and multiplication of such pairs, writes $0 + 1i$ as $i$, and leaves it to the reader to verify that $i^2 = -1$.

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

Axler [\[2\]](#ref-axler2024linear), Definition 1.1, p. 2 defines $\mathbb{C}$ as the set of ordered pairs $(a, b)$ of real numbers, written $a + bi$, and Axler [\[2\]](#ref-axler2024linear), Definition 4.1, p. 120 defines the real and imaginary parts.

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

Axler [\[2\]](#ref-axler2024linear), Definition 1.1, p. 2 takes these two formulas as the definitions of addition and multiplication.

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

> **NOTE:**
>
> **Definition 6 (Complex conjugate)** The **complex conjugate** [\[4\]](#ref-wikipedia_complex_conjugate) of a complex number $z = a + b\,i$ ([Definition 2](#def-complex-number)) is
>
> $$\overline{z} \stackrel{\text{def}}{=}a - b\,i.$$

Axler [\[2\]](#ref-axler2024linear), Definition 4.2, p. 120 gives the same definition, as $\overline{z} = \operatorname{Re} z - (\operatorname{Im} z)\,i$.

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

Axler [\[2\]](#ref-axler2024linear), Definition 4.2, p. 120 gives the same definition.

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

Axler [\[2\]](#ref-axler2024linear), result 4.4, p. 121 lists this identity among the properties of complex numbers.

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

> **NOTE:**
>
> **Definition 8 (Complex polynomial)** A **complex polynomial** is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $g: \mathbb{C}\to \mathbb{C}$ that can be written as
>
> $${g\mathopen{}\left(z\right)\mathclose{}} = {a_{d}} z^{d} + {a_{d- 1}} z^{d- 1} + \cdots + {a_{1}} z+ {a_{0}}
> \tag{1}$$
>
> for some [integer](https://morrison-lab.github.io/mcs/chapters/divisibility.html#def-integers) $d\ge 0$ and [complex numbers](#def-complex-number) ${a_{0}}, \ldots, {a_{d}}$ with ${a_{d}} \ne 0$ [\[2, Ch. 4\]](#ref-axler2024linear), p. 122, [\[5\]](#ref-wikipedia_complex_polynomial).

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
> **Definition 9 (Root of a polynomial)** A **root** of a [complex polynomial](#def-complex-polynomial) is a [complex number](#def-complex-number) at which that [polynomial](algebra-polynomials.llms.md#def-polynomial) [equals](#def-complex-equality) $0$ [\[2\]](#ref-axler2024linear), Definition 4.5, p. 122, [\[6\]](#ref-wiktionary_root). In symbols, $r$ is a root of $g$ when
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
> **Theorem 5 (Fundamental theorem of algebra: every complex polynomial of degree at least one has a root)** Every [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) at least one has a [root](#def-polynomial-root) among the [complex numbers](#def-complex-number) [\[2\]](#ref-axler2024linear), Result 4.12, p. 125. In symbols, if $g$ is a complex polynomial of degree $d\ge 1$, then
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
> *Remark 3* (These notes do not prove the fundamental theorem of algebra). Axler [\[2\]](#ref-axler2024linear), Result 4.12, p. 125 proves the [fundamental theorem of algebra](#thm-fundamental-algebra), and says that every proof of it needs some analysis. The proof shows that there is a [root](#def-polynomial-root), but it does not give a way to find one.

> **NOTE:**
>
> **Theorem 6 (Every complex polynomial of degree at least one is a product of polynomials of degree one)** Every [complex polynomial](#def-complex-polynomial) of [degree](algebra-polynomials.llms.md#def-polynomial-degree) at least one is its [leading coefficient](algebra-polynomials.llms.md#def-polynomial-leading-coefficient) times [polynomials](algebra-polynomials.llms.md#def-polynomial) of degree one, as many of them as its degree. In symbols, if $g$ has degree $d\ge 1$ and leading coefficient ${a_{d}}$, then there are [complex numbers](#def-complex-number) $r_1, \ldots, r_{d}$ with
>
> $${g\mathopen{}\left(z\right)\mathclose{}} = {a_{d}} {\mathopen{}\left(z - r_1\right)\mathclose{}} {\mathopen{}\left(z - r_2\right)\mathclose{}} \cdots {\mathopen{}\left(z - r_{d}\right)\mathclose{}}
> \quad \text{for every } z\in \mathbb{C}.
> \tag{8}$$
>
> The list $r_1, \ldots, r_{d}$ is unique except for its order [\[2\]](#ref-axler2024linear), Result 4.13, p. 126.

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
