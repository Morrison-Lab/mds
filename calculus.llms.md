# Calculus

Code

Published

Last modified: 2027-01-01 20:03:18 (PST)

The calculus notes are split across these pages:

- [Derivatives](calculus-derivatives.llms.md): [limits](calculus-derivatives.llms.md#def-limit) and [derivatives](calculus-derivatives.llms.md#def-derivative), [derivative](calculus-derivatives.llms.md#def-derivative) rules, [tangent lines](calculus-derivatives.llms.md#def-tangent-line), and [linear approximation](calculus-derivatives.llms.md#def-linear-approximation).
- The [Exponential Growth and Decay](calculus-exponential-growth.llms.md) page: [doubling time](calculus-exponential-growth.llms.md#def-doubling-time) and [half-life](calculus-exponential-growth.llms.md#def-half-life).
- [Taylor Series](calculus-taylor-series.llms.md): Taylor and [Maclaurin polynomials](calculus-taylor-series.llms.md#def-maclaurin-polynomial), and [Taylor series](calculus-taylor-series.llms.md#def-taylor-series).
- The [Antiderivatives and Integrability](calculus-integration.llms.md) page: antiderivatives and regularity conditions.
- The [Mean Value Theorem](calculus-mean-value-theorem.llms.md) page: [the theorem itself](calculus-mean-value-theorem.llms.md#thm-mean-value), and what the [derivative](calculus-derivatives.llms.md#def-derivative) says about the whole function.
- The [Fundamental Theorem of Calculus](calculus-ftc.llms.md) page: [the theorem itself](calculus-ftc.llms.md#thm-ftc), and how to evaluate an [integral](calculus-integration.llms.md#def-riemann-integral) with it.
- The [Substitution and Integration by Parts](calculus-substitution-parts.llms.md) page: the [substitution rule](calculus-substitution-parts.llms.md#thm-substitution-rule) and [integration by parts](calculus-substitution-parts.llms.md#thm-integration-by-parts).
- The [Improper Integrals](calculus-improper-integrals.llms.md) page: [integrals up to infinity](calculus-improper-integrals.llms.md#def-improper-integral) and the [gamma function](calculus-improper-integrals.llms.md#def-gamma-function).
- The [Comparing Sums with Integrals](calculus-integral-test.llms.md) page: the [integral test](calculus-integral-test.llms.md#thm-integral-test) for a [convergent series](algebra-series.llms.md#def-convergent-series).
- [Double Integrals and Fubini’s Theorem](calculus-double-integrals.llms.md): double integrals over rectangles and non-rectangular regions, and Fubini’s and Tonelli’s theorems.

A link to a section, theorem or definition on this page from before the split goes on to the page that now holds it.

# 1 Further reading

- Kaplan [\[1\]](#ref-mosaiccalc)
- Khuri [\[2\]](#ref-khuri2003advanced)
- Banner [\[3\]](#ref-calclifesaver)
- Larson and Edwards [\[4\]](#ref-larsonCalc11e)
- Miller [\[5\]](#ref-problifesavercalc) The calculus review exercises and worked solutions across these pages and on the [Partial Derivatives and Gradients](https://morrison-lab.github.io/vcods/vector-calculus-gradients.html) page are adapted from this supplemental review chapter.
  - <http://www.youtube.com/watch?v=xYzQL0TUtBA>
  - <http://www.youtube.com/watch?v=Ps2SBo_WjoE>
- Grinberg [\[6\]](#ref-realanalysislifesaver) (the rigorous foundations behind these results)
- [Real Analysis, The Game](https://adam.math.hhu.de/g/alexkontorovich/realanalysisgame) by Alex Kontorovich is a free browser game in which you prove the rigorous foundations behind these results in [Lean](https://lean-lang.org/), a programming language that checks proofs, with nothing to install. Its lectures cover the [convergence](algebra-polynomials.llms.md#def-convergent-sequence) of [sequences](https://morrison-lab.github.io/mcs/functions.html#def-sequence) and [series](algebra-polynomials.llms.md#def-infinite-sum), [limits](calculus-derivatives.llms.md#def-limit) of [functions](https://morrison-lab.github.io/mcs/functions.html#def-function), [continuous functions](calculus-integration.llms.md#def-continuous), the [derivative](calculus-derivatives.llms.md#def-derivative), and the [Riemann integral](calculus-integration.llms.md#def-riemann-integral). It is optional: it teaches Lean along the way, and you can skip it without losing anything the notes need.
- The [calculus page of the ML Glossary](https://ml-cheatsheet.readthedocs.io/en/latest/calculus.html) is a one-page review for readers of machine learning books, with short Python programs beside the [formulas](https://morrison-lab.github.io/mcs/chapters/recurrences-growth.html#def-closed-form-expression).
- Nield [\[7\]](#ref-nield2022essential) is a short, code-driven review of the calculus used in data science (Chapter 1), with Python examples and little rigor.
- [Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) is a 12-video YouTube playlist by Grant Sanderson (3Blue1Brown) that develops geometric and visual intuition for limits, derivatives, product and chain rules, implicit differentiation, integration, and Taylor series.
- [Calculus I](https://www.youtube.com/playlist?list=PLHXZ9OQGMqxfT9RMcReZ4WcoVILP4k6-m) and [Calculus II](https://www.youtube.com/playlist?list=PLHXZ9OQGMqxc4ySKTIW19TLrT91Ik9M4n) are full-course YouTube playlists by Trefor Bazett. Calculus I covers [limits](calculus-derivatives.llms.md#def-limit), [derivatives](calculus-derivatives.llms.md#def-derivative), and [integrals](calculus-integration.llms.md#def-riemann-integral). Calculus II covers techniques of integration, [series](algebra-polynomials.llms.md#def-infinite-sum), Taylor series, and parametric and polar curves.

# 2 University courses

- [MATH 124, Calculus and Analytic Geometry I](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164334) at Western Washington University covers [rates](algebra-sums.llms.md#def-rate) of change, [derivatives](calculus-derivatives.llms.md#def-derivative) and their use in optimization, and [antiderivatives](calculus-integration.llms.md#def-antiderivative).
- [MATH 125, Calculus and Analytic Geometry II](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164335) at Western Washington University covers the [definite integral](calculus-integration.llms.md#def-riemann-integral), techniques of integration, and an introduction to differential equations.
- [MATH 226, Limits and Infinite Series](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164346) at Western Washington University treats [limits](calculus-derivatives.llms.md#def-limit) of [functions](https://morrison-lab.github.io/mcs/functions.html#def-function) and [sequences](https://morrison-lab.github.io/mcs/functions.html#def-sequence) formally, with epsilon-delta proofs, and covers tests for the [convergence](algebra-polynomials.llms.md#def-convergent-sequence) of series and [Taylor series](calculus-taylor-series.llms.md#def-taylor-series). Branko Curgus’s [Spring 2021 page for the course](https://faculty.curgus.wwu.edu/Courses/226_202120/226.html) has its course materials.
- [MATH 312, Proofs in Elementary Analysis](https://catalog.wwu.edu/preview_course_nopop.php?catoid=23&coid=164351) at Western Washington University covers open and closed [sets](https://morrison-lab.github.io/mcs/sets.html#def-set) in the line and plane, sequences, the axiom that a set of [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) that is [bounded above](algebra-convexity.llms.md#def-bounded-above) has a [least upper bound](algebra-convexity.llms.md#def-supremum), and [continuous functions](calculus-integration.llms.md#def-continuous), with an emphasis on writing proofs. Branko Curgus’s [Fall 2025 page for the course](https://faculty.curgus.wwu.edu/Courses/312_202540/312.html) has its course materials.
- Garfinkel et al. [\[8\]](#ref-garfinkel2022teaching) describe a course at the University of California, Los Angeles, that teaches calculus and linear algebra to life science students through models of how organisms and populations change over time. Its textbook is *Modeling Life* [\[9\]](#ref-garfinkel2017modeling). Its [videos](https://modelinginbiology.github.io/Videos/) are free to watch.

# References

\[1\]

D. Kaplan, *MOSAIC calculus*. www.mosaic-web.org, 2022. Available: [www.mosaic-web.org](https://www.mosaic-web.org)

\[2\]

A. I. Khuri, *Advanced calculus with applications in statistics*. John Wiley & Sons, 2003. doi: [10.1002/0471394882](https://doi.org/10.1002/0471394882).

\[3\]

A. D. Banner, *The calculus lifesaver : All the tools you need to excel at calculus*. in A princeton lifesaver study guide. Princeton, New Jersey: Princeton University Press, 2007. Available: <https://press.princeton.edu/books/paperback/9780691130880/the-calculus-lifesaver>

\[4\]

R. Larson and B. H. Edwards, *Calculus*, 11th ed. Boston, MA: Cengage Learning, 2018. Available: <https://www.cengage.com/c/calculus-11e-larson/>

\[5\]

S. J. Miller, *The probability lifesaver: Calculus review problems*. 2016. Available: <https://web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/index.htm#:~:text=http%3A//web.williams.edu/Mathematics/sjmiller/public_html/probabilitylifesaver/supplementalchap_calcreview.pdf>

\[6\]

R. Grinberg, *The real analysis lifesaver: All the tools you need to understand proofs*, 1st ed. in Princeton lifesaver study guides. Princeton: Princeton University Press, 2017. Available: <https://press.princeton.edu/books/paperback/9780691172934/the-real-analysis-lifesaver>

\[7\]

T. Nield, *Essential math for data science: Take control of your data with fundamental linear algebra, probability, and statistics*. Sebastopol, CA: O’Reilly Media, 2022.

\[8\]

A. Garfinkel, S. Bennoun, E. Deeds, and B. Van Valkenburgh, “Teaching dynamics to biology undergraduates: The UCLA experience,” *Bulletin of Mathematical Biology*, vol. 84, no. 3, p. 43, 2022, doi: [10.1007/s11538-022-00999-4](https://doi.org/10.1007/s11538-022-00999-4).

\[9\]

A. Garfinkel, J. Shevtsov, and Y. Guo, *Modeling life: The mathematics of biological systems*. Springer, 2017. doi: [10.1007/978-3-319-59731-7](https://doi.org/10.1007/978-3-319-59731-7).

Back to top
