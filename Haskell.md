Naproche is written in the functional programming language [*Haskell*][haskell].
On this page you find information about the Haskell setup that is required/recommended to develop Naproche.


# Learning Haskell

There are many textbooks and tutorials about Haskell freely available on the web.
See e.g. <https://wiki.haskell.org/Tutorials> for an overview.


# GHCup

[*GHCup*][ghcup] is a tool for managing your Haskell infrastructure.
It allows to easily install, manage and update the components of your Haskell toolchain.
Though it is not necessary to use GHCup for those tasks, it can make your life a lot easier.

See <https://www.haskell.org/ghcup/install/> for installation instructions.


# Haskell IDEs

There are many text editors that can be used as an IDE for Haskell.
See e.g. <https://wiki.haskell.org/IDEs> for an overview.

Note that many text editory require a *Haskell language server* (*HLS*) to be used as a Haskell IDE.
If you have set up GHCup, you can easily install different versions of HLS via `ghcup install hls <version>`.


# Stack

Naproche is provided as a [*Stack*][stack] project.
Stack is a tool to build Haskell projects and manage their dependencies.

Note that Isabelle automatically downloads Stack to `$HOME/.isabelle/contrib/stack-...` when you build Naproche for the first time.
It is highly recommended to use this automatically downloaded version of Stack if you ever have to run Stack (in the context of Naproche) manually.

If you have good reasons to use a different version of Stack though, see <https://docs.haskellstack.org/en/stable/#how-to-install-stack> for installation instructions.
Note that if you have set up GHCup, you can easily install different versions of Stack via `ghcup install stack <version>`.


# Hoogle

[*Hoogle*][hoogle] is a search engine for many standard Haskell libraries.
Those libraries can be searched by either function name or by (approximate) type signature via Hoogle's web interface:
<https://hoogle.haskell.org/>

To be able to use Hoogle also on the code base of Naproche, you have to set up a local Hoogle server (via Stack, see [above](#stack)) via the following steps:

  1.  Generate a local Hoogle database for the Naproche code and the libraries it depends on (from within the root directory of your local Naproche repository):

      ```
      stack hoogle -- generate --local
      ```

  2.  Start a local Hoogle server (from within the root directory of your local Naproche repository):

      ```
      stack hoogle -- server --local --port=8080
      ```

  3.  Open <http://localhost:8080> in your favourite web browser.


# Haddock

[*Haddock*][haddock] is a tool for automatically generating documentation from annotated Haskell source code.
When editing the source code of Naproche, it is highly recommended to equip all Haskell source files you add or change with Haddock annotations.

See <https://haskell-haddock.readthedocs.io/latest/markup.html> for a guide on how to annotate Haskell code with Haddock.


[haskell]: <https://en.wikipedia.org/wiki/Haskell>
[stack]: <https://docs.haskellstack.org/en/stable/>
[ghcup]: <https://www.haskell.org/ghcup/>
[hoogle]: <https://hoogle.haskell.org/>
[haddock]: <https://haskell-haddock.readthedocs.io/latest/>