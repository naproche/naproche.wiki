Naproche formalizations can be embedded into [LaTeX](https://www.latex-project.org/) documents.
To this end, Naproche provides two LaTeX packages for typesetting Naproche formalizations in LaTeX:

1. A "beginner-friendly" package ([`math/examples/latex/naproche.sty`](https://github.com/naproche/naproche/blob/master/math/examples/latex/naproche.sty), documented in [`math/examples/latex/naproche.sty`](https://github.com/naproche/naproche/blob/master/math/examples/latex/naproche.pdf))
   intended to be used for small example formalizations that
   - do **not** depend on libraries of Naproche formalizations *and*
   - are **not** intended to be converted to interactive HTML.

2. An "advanced" [sTeX](https://ctan.org/pkg/stex)-based package (`math/latex/lib/naproche.sty`)
   intended to be used for larger formalization projects that
   - may depend on libraries of Naproche formalizations *or*
   - are intended to be converted to interactive HTML.


# Prerequisites

Before contributing to any of the LaTeX packages listed above, ensure that you have an up-to-date version
of [TeX Live](https://tug.org/texlive/) set up on your system. It is strongly recommended to set up TeX Live
manually and *not* via a package manager. Installation instructions for Linux, macOS and Windows can be found
via the following links:

- Linux: <https://tug.org/texlive/quickinstall.html>
- macOS: <https://tug.org/texlive/quickinstall.html> or <https://tug.org/mactex/>
- Windows: <https://tug.org/texlive/windows.html>

Note that downloading all required LaTeX packages during the setup of TeX Live may take some time.

For details and more information about TeX Live see [*The TeX Live Guide*](https://tug.org/texlive/doc/texlive-en/texlive-en.pdf).

Moreover, ensure you are familiar with the content of the following documents:

- [*LaTeX for authors*](https://www.latex-project.org/help/documentation/usrguide.pdf)
- [*LaTeX for package and class authors*](https://www.latex-project.org/help/documentation/clsguide.pdf)
- [*How to Package Your LaTeX Package*](https://latex.org.uk/info/dtxtut/dtxtut.pdf)

Before contributing to the "advanced" LaTeX package, also ensure that you are familiar with LaTeX's
L3 programming layer (expl3). The below list provides some useful references for expl3.

- [*The expl3 package and LaTeX3 programming*](https://texdoc.org/serve/expl3.pdf/0): A short introduction to expl3
- [*The LaTeX3 Interfaces*](https://texdoc.org/serve/interface3.pdf/0): The reference documentation for expl3
- [*The LaTeX3 Sources*](https://texdoc.org/serve/source3.pdf/0): The typset sources for expl3
