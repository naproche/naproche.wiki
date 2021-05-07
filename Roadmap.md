# Future work on refactor-backend

Various tasks:
 - integrate with PIDE again
 - get all examples to run


## A nicer webinterface

I think it would be nice if one could write (simple) lecture notes in Naproche on the web. I think a good editor for this would be [React Page](https://github.com/react-page/react-page) (our current webinterface is in Vue.js but porting it to React seems not too difficult). React page supports custom components and so one can overwrite paragraphs and headings to [look like Latex](https://latex.now.sh/). Even TikZ support would be possible [with this package](https://github.com/kisonecat/tikzjax). Attention should be paid that all of this can be rendered statically: While it is okay for an editor of the lecture notes to download 20MB+, it wouldn't be okay for random users of the site!