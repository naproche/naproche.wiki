It would be nice if one could edit lecture notes online with Naproche.
There are a few possibilities:

 1. Edit Naproche directly on the Web: Certainly preferable but currently too slow for real workloads (~8x slower than on commandline
    and provers are problematic as well). A nice editor for this would be [React Page](https://github.com/react-page/react-page).

 2. Export Naproche Documents into a nice webinterface. This could work better, because we can do all the hard lifting locally.
    Normal text could be made to [look like Latex](https://latex.now.sh/). Diagrams could be rendered by [this](https://github.com/kisonecat/tikzjax),
    but probably it is better if we convert all this into images.

This could be really great for students that want to step through the proofs, because we can give them at any level of granularity! Also, one can link notions to their definition site and do fancy things like exporting flash cards for all definitions in a script.