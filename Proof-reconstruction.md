Naproche-SAD has historically made many transformations in the backend
which has sometimes lead to inconsistencies and has made it harder to trust
the results verified by Naproche. With the new backend, however, we are close
to fixing these problems once and for all by emitting proofs in a widely accepted
format (TSTP).

Naproche-SAD now does two big transformation steps: One from the Forthel language
to an internal type theory and another from that type theory to proof tasks given
to the eprover. The first transformation cannot be checked for correctness, but
one can usually verify this manually by looking at the `-T` output or the hints
in Isabelle-Naproche.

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
