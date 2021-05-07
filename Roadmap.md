# Future work on refactor-backend

Various tasks:
 - integrate with PIDE again
 - get all examples to run


## Using modules to support "Little Theories"

"Little Theories" refers to the organizational principle that mathematical theories should be based on small axiom systems
that are proved consistent by a model in a different axiom system (which ultimately should be modeled by ZFC or a similar theory).
Lean doesn't do this: Instead Lean programs are build relatively directly on the logical foundations of the Lean Kernel.
From what I can tell, this causes quite a few problems: Issues of representation become more important than they should be
(for example for performance: Lean 3 can produce only the first few digits of pi).
It seems to me as if a module system as present in SML could help here. Naproche Theories would become module signatures
asking for the presence of specific axioms and a module implementation could supply these by proving the axioms as theorems.
This is a research task, but certainly a promising direction to go into. If you are interested in this, you might want to
[read on the design space of ML modules](https://apps.dtic.mil/dtic/tr/fulltext/u2/a457064.pdf).

## A nicer webinterface

I think it would be nice if one could write (simple) lecture notes in Naproche on the web. I think a good editor for this would be [React Page](https://github.com/react-page/react-page) (our current webinterface is in Vue.js but porting it to React seems not too difficult). React page supports custom components and so one can overwrite paragraphs and headings to [look like Latex](https://latex.now.sh/). Even TikZ support would be possible [with this package](https://github.com/kisonecat/tikzjax). Attention should be paid that all of this can be rendered statically: While it is okay for an editor of the lecture notes to download 20MB+, it wouldn't be okay for random users of the site!