# Better Type Checking

We currently type check using an approach similar to [A Second Look at Overloading](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.27.2072&rep=rep1&type=pdf) with coercions. This works very well also for exporting but there are
a few cases were we can do better:

Assume `f` was introduced as a function that maps sets to sets. Then saying `x \in f(y)` is totally natural, but our current approach can't handle it. Instead of making the type system more complex, I propose that we add something similar to type classes: We gather facts about our objects as we check the statements and then solve type-based questions using a type class algorithm. That would also be more similar to the behaviour of the old Naproche-SAD.

 - See [Tabled Typeclass Resolution](https://arxiv.org/abs/2001.04301)
 - How do we turn typeclass-based typings (`isSet`) back into types for exporting?

## Error slices 

A paper I found by chance, that seems very promising [Type error slicing in implicitly typed higher-order languages](https://www.sciencedirect.com/science/article/pii/S016764230400005X). This could be really nice in a natural language context.


# How to Implement Theories

Options:

 1. Don't implement theories. "Little Theories" are sufficient: 
    it refers to the organizational principle that mathematical theories should be based on small axiom systems
    that are proved consistent by a model in a different axiom system (which ultimately should be modeled by ZFC or a similar theory).

 2. Something, something module systems: [an overview](https://apps.dtic.mil/dtic/tr/fulltext/u2/a457064.pdf).


# Move Naproche Documents to the Web

It would be nice if one could edit lecture notes online with Naproche.
There are a few possibilities:

 1. Edit Naproche directly on the Web: Certainly preferable but currently too slow for real workloads (~8x slower than on commandline
    and provers are problematic as well). A nice editor for this would be [React Page](https://github.com/react-page/react-page).

 2. Export Naproche Documents into a nice webinterface. This could work better, because we can do all the hard lifting locally.
    Normal text could be made to [look like Latex](https://latex.now.sh/). Diagrams could be rendered by [this](https://github.com/kisonecat/tikzjax),
    but probably it is better if we convert all this into images.

This could be really great for students that want to step through the proofs, because we can give them at any level of granularity! Also, one can link notions to their definition site and do fancy things like exporting flash cards for all definitions in a script.


# Proof Reconstruction

Naproche has historically made many transformations in the backend
which has sometimes lead to inconsistencies and has made it harder to trust
the results verified by Naproche. With the new backend *[reference needed]*, however, we are close
to fixing these problems once and for all by emitting proofs in a widely accepted
format (TSTP).

Naproche now *[reference needed]* does two big transformation steps: One from the ForTheL language
to an internal type theory and another from that type theory to proof tasks given
to the E prover. The first transformation cannot be checked for correctness, but
one can usually verify this manually by looking at the `-T` output or the hints
in Isabelle/Naproche.

The second transformation now happens exclusively in the `SAD/Core/Task.hs` file. It
takes the tactics which are introduced as constructors of the `Proof` type and 
turns them into tasks given to the external prover. Since the external prover emits
proof objects, we can parse these objects and stitch them together in a way of undoing
the tactics. For example given a case distinction:
```
Case x = y. stmt
Case x != y. stmt
```
We would get three proofs from eprover: P1: `x = y => stmt`, P2: `x != y => stmt` and P3:`x = y or x != y`.
We can then construct a proof object for `stmt` by adding `x != y or` to each clause of P1,
adding `x = y or` to each clause of P2 and then add a final inference step at the bottom of the proof.
We can then give an explicit proof object in TSTP syntax for each lemma using just the stated axioms,
which would eliminate all doubts about the correctness of the backend.

Required knowledge:
  - First order logic
  - Haskell: general programming skill including monads and parsers.

Necessary steps:
  - understand the `-p` output from the eprover
  - write a parser for the `-p` output
  - Extend the `SAD/Core/Tactic.hs` code to unroll tactics as described above

Possible directions for further work:
  - Find the used axioms/lemmata of each proof and use this for better caching:
    At the moment a proof leaves the cache when any definition/axiom/lemma above
    it changes, but it would be better if this only happened when the changed
    declaration was used in the proof.
  - Store the proof object in the cache and "warm-start" eprover when one of its
    lemma-dependencies changes.


# Query-Based Compilers

There are two cases for query-based compilers:

 1. Naproche will always be slow. Even when we optimize more, with everything we want to do we are looking at
    roughly 100-300 ms for every 1000 lines. Which is okay, but not great. If we cache the intermediate results
    of type checking, we can potentially in a LSP context check only the block where the user changed stuff and
    then we will get pretty good performance.

 2. LSP in general seems to require lots of query-based stuff. See https://github.com/haskell/lsp

Interesting approaches:
  - [Salsa](https://salsa-rs.github.io/salsa/videos.html) based on the rust type-checker
  - [Build systems](https://www.microsoft.com/en-us/research/uploads/prod/2018/03/build-systems-final.pdf) similar to the Haskell tooling
