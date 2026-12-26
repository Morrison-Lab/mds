# Understanding Math and Manipulating It

Code

Published

Last modified: 2026-12-25 20:46:21 (PST)

Learning a piece of mathematics has two parts: carrying out its steps correctly, and knowing what the steps and the answer say. You may wonder which part should come first. Mathematicians, teachers, and researchers have given different answers.

# 1 Practice first

John von Neumann is said to have told a physicist who did not understand a method for solving equations:

> Young man, in mathematics you don’t understand things. You just get used to them.

One reading is that a new idea feels strange at first even when every step is clear, and that the feeling fades with use. Taken literally, though, the quotation denies that anyone understands mathematics, which the authors in the next section dispute.

The quotation also reaches us indirectly. Gary Zukav reports it in a footnote, from a story that Felix Smith of the Stanford Research Institute told about a friend [\[1, p. 208\]](#ref-zukav1979dancing).

[David Root](https://mtt.org/profile/david-root/) once gave similar advice to Ezra Morrison, an author of these notes: don’t worry at first about the meaning of the math, work out how to do the math analytically, and the understanding will emerge later.

Barbara Oakley, an engineering professor who learned math as an adult, argues that repeated practice is what builds understanding [\[2\]](#ref-oakley2014rewired).

# 2 Understanding first

Skemp [\[3\]](#ref-skemp1976relational) separated two kinds of understanding:

- With *instrumental* understanding, a student can use a rule without knowing why it works.
- With *relational* understanding, a student knows both what to do and why it works.

Skemp argued for teaching the second kind, because a student who knows why a rule works can adapt it to a new problem and remembers it better.

William Thurston, a mathematician who won the Fields Medal, described understanding as the goal of the whole subject. It is common, he wrote, for people who are new to computers to run large computations, and to find out that “what they really want is usually not some collection of ‘answers’—what they want is *understanding*” [\[4\]](#ref-thurston1994proof).

Thurston also pointed out that one idea can be understood in many ways. His example was the [derivative](calculus-derivatives.llms.md#def-derivative).

> **NOTE:**
>
> **Example 1 (Four views of one derivative)** Take $f(x) = x^2$ at $x = 3$. Four of the views given in Thurston [\[4\]](#ref-thurston1994proof) describe the same number:
>
> - **Symbolic:** the [power rule](calculus-derivatives.llms.md#thm-deriv-polynomial) gives $f'(x) = 2x$, so $f'(3) = 6$.
> - **Geometric:** the [tangent line](calculus-derivatives.llms.md#def-tangent-line) to the [graph](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) at $x = 3$ has [slope](algebra-polynomials.llms.md#def-slope) $6$.
> - **Speed:** if a car has gone $x^2$ meters after $x$ seconds, its speed at $3$ seconds is $6$ meters per second.
> - **Approximation:** near $x = 3$, the function is close to $9 + 6(x - 3)$. At $x = 3.1$, that gives $9.6$, and the exact value is $9.61$.
>
> A student who knows only the first view can compute the $6$. The other three say what the $6$ is good for. [Figure 1](#fig-derivative-views) draws the second view and the fourth.
>
> > **NOTE:**
> >
> > Code: draw the function and its tangent line
> >
> > ``` downlit
> > views_x <- seq(2, 4, by = 0.02)
> > views_names <- c("function", "tangent line")
> > views_data <- tibble::tibble(x = views_x) |>
> >   dplyr::mutate(
> >     `function` = x^2,
> >     `tangent line` = 9 + 6 * (x - 3)
> >   ) |>
> >   tidyr::pivot_longer(
> >     dplyr::all_of(views_names),
> >     names_to = "curve",
> >     values_to = "height"
> >   ) |>
> >   labelled::set_variable_labels(
> >     x = "Value of x",
> >     height = "Height"
> >   )
> > views_point <- tibble::tibble(x = 3, height = 9)
> > views_colors <- c("#0072B2", "#D55E00")
> > views_types <- c("solid", "dashed")
> > views_data |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x, y = height) +
> >   ggplot2::geom_line(
> >     ggplot2::aes(color = curve, linetype = curve),
> >     linewidth = 0.9
> >   ) +
> >   ggplot2::geom_point(data = views_point, size = 3) +
> >   ggplot2::scale_color_manual(values = views_colors) +
> >   ggplot2::scale_linetype_manual(values = views_types) +
> >   ggplot2::labs(color = NULL, linetype = NULL) +
> >   ggplot2::theme_bw() +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > [![Graph of x squared for x from 2 to 4, a solid blue curve that rises from 4 to 16. A dashed vermilion line with slope 6 touches the curve at a black point at x equal to 3 and height 9. Close to the point the line and the curve look the same. At both ends the curve is above the line, by 1.](learning-math_files/figure-html/unnamed-chunk-1-1.png)](learning-math_files/figure-html/unnamed-chunk-1-1.png "Figure 1: The function f(x) = x^2 and its tangent line at x = 3, which has slope 6.")
> >
> > Figure 1: The function $f(x) = x^2$ and its [tangent line](calculus-derivatives.llms.md#def-tangent-line) at $x = 3$, which has [slope](algebra-polynomials.llms.md#def-slope) $6$.

# 3 Each one helps the other

Studies of students learning mathematics support both sides. In experiments with decimals, children who began with more understanding gained more skill, and children who gained more skill then gained more understanding [\[5\]](#ref-rittlejohnson2001developing). A later review of the evidence, titled *Not a One-Way Street*, concluded that each kind of knowledge supports the other [\[6\]](#ref-rittlejohnson2015oneway). These studies do not settle which one a course should teach first.

These notes therefore give you both to work with. Where they include a [derivation](https://morrison-lab.github.io/mcs/chapters/direct-proof.html#def-derivation), you can practice its steps. Where they include an example or a figure, you can use it to see what a result says.

- If you can follow the steps but don’t see their purpose, finish the steps, look at an example, and come back to the result later.
- If you see the idea but can’t carry out the steps, work the exercises until the steps are routine.
- If a concept still feels strange after you can use it, practice with several views of it and compare them, as in [Example 1](#exm-derivative-views). Thurston wrote that he came back to each view of the [derivative](calculus-derivatives.llms.md#def-derivative) later “with added meaning and understanding” [\[4\]](#ref-thurston1994proof).

# Further reading

- [Terence Tao, *There’s more to mathematics than rigour and proofs*](https://terrytao.wordpress.com/career-advice/theres-more-to-mathematics-than-rigour-and-proofs/) describes three stages of learning mathematics: intuitive, then rigorous, then intuitive again with the rigor to support it.
- [A discussion of the von Neumann quotation](https://www.reddit.com/r/math/comments/ubcvrv/young_man_in_mathematics_you_dont_understand/) takes place on Reddit’s mathematics forum.

# References

\[1\]

G. Zukav, *The dancing Wu Li masters: An overview of the new physics*. New York: Bantam Books, 1980.

\[2\]

B. Oakley, “How I rewired my brain to become fluent in math,” *Nautilus*, 2014, Available: <https://nautil.us/how-i-rewired-my-brain-to-become-fluent-in-math-235085/>

\[3\]

R. R. Skemp, “Relational understanding and instrumental understanding,” *Mathematics Teaching*, vol. 77, pp. 20–26, 1976.

\[4\]

W. P. Thurston, “On proof and progress in mathematics,” *Bulletin of the American Mathematical Society*, vol. 30, no. 2, pp. 161–177, 1994, doi: [10.1090/S0273-0979-1994-00502-6](https://doi.org/10.1090/S0273-0979-1994-00502-6).

\[5\]

B. Rittle-Johnson, R. S. Siegler, and M. W. Alibali, “Developing conceptual understanding and procedural skill in mathematics: An iterative process,” *Journal of Educational Psychology*, vol. 93, no. 2, pp. 346–362, 2001, doi: [10.1037/0022-0663.93.2.346](https://doi.org/10.1037/0022-0663.93.2.346).

\[6\]

B. Rittle-Johnson, M. Schneider, and J. R. Star, “Not a one-way street: Bidirectional relations between procedural and conceptual knowledge of mathematics,” *Educational Psychology Review*, vol. 27, no. 4, pp. 587–597, 2015, doi: [10.1007/s10648-015-9302-x](https://doi.org/10.1007/s10648-015-9302-x).

Back to top
