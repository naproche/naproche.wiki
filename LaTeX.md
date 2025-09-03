Naproche formalizations can be embedded into LaTeX documents.
To this end, Naproche provides two LaTeX packages for typesetting Naproche formalizations in LaTeX:

1. A "beginner-friendly" LaTeX2e-based package (`math/examples/lang/naproche.sty`)
   intended to be used for small example formalizations that
   - do **not** depend on libraries of Naproche formalizations *and*
   - are **not** intended to be converted to interactive HTML.

2. An "advanced" LaTeX3- and [sTeX](https://ctan.org/pkg/stex)-based package (`math/latex/lib/naproche.sty`)
   intended to be used for larger formalization projects that
   - depend on libraries of Naproche formalizations *or*
   - are intended to be converted to interactive HTML.


# Resources

Before contributing to any of the LaTeX packages listed above, make sure that you are familiar with the content of
the following documents:

- [*LaTeX for authors*](https://www.latex-project.org/help/documentation/usrguide.pdf)
- [*LaTeX for package and class authors*](https://www.latex-project.org/help/documentation/clsguide.pdf)

Before contributing to the "advanced" LaTeX package, also make sure that you are familiar with LaTeX's
L3 programming layer (expl3). The below list provides some useful references to expl3.

- [*The expl3 package and LaTeX3 programming*](https://texdoc.org/serve/expl3.pdf/0): A short introduction to expl3
- [*The LaTeX3 Interfaces*](https://texdoc.org/serve/interface3.pdf/0): The reference documentation for expl3
- [*The LaTeX3 Sources*](https://texdoc.org/serve/source3.pdf/0): The typset sources for expl3
