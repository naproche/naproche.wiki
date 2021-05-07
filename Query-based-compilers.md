There are two cases for query-based compilers:

 1. Naproche will always be slow. Even when we optimize more, with everything we want to do we are looking at
    roughly 100-300 ms for every 1000 lines. Which is okay, but not great. If we cache the intermediate results
    of type checking, we can potentially in a LSP context check only the block where the user changed stuff and
    then we will get pretty good performance.

 2. LSP in general seems to require lots of query-based stuff. See https://github.com/haskell/lsp

Interesting approaches:
  - [Salsa](https://salsa-rs.github.io/salsa/videos.html) based on the rust type-checker
  - [Build systems](https://www.microsoft.com/en-us/research/uploads/prod/2018/03/build-systems-final.pdf) similar to the Haskell tooling