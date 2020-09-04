Welcome Visitors!

Let's build a [Pattern Language](https://wiki.c2.com/?PatternLanguage) for object capability ([[ocap|Ocap Discipline]]) patterns, especially their use in secure [[JavaScript]] and [[Rholang]].

  - [[Facet]]
  - [[CareTaker]]
  - [[SealerUnsealer]]
  - [[PetNames]]
  - [[NotaryInspector]]
  - [[ClaimCheck]]

[E in a Walnut](http://wiki.erights.org/wiki/Category:Walnut) by Marc Stiegler in 2000 is one of the earliest and best works containing a selection of [ocap patterns](http://wiki.erights.org/wiki/Walnut/Secure_Distributed_Computing/Capability_Patterns).

The [A Rholang tutorial](https://github.com/rchain/rchain/blob/master/docs/rholang/rholangtut.md) by Mike Stay and the rchain core team in 2018 shows how to use several of them in [[Rholang]].

## What about [my language]?

If your language has memory safety and encapsulation, and you can keep the global namespace to immutable data, you should be able to use object capability discipline.

 - [[DisciplinedPython]] is a convention for using ocap discipline in python.
 - [[Monte]] is another ocap language in the tradition of E and python.
 - [Joe-E](https://people.eecs.berkeley.edu/~daw/papers/joe-e-ndss10.pdf) showed how to do it in Java in 2008
 - [Emily](https://www.hpl.hp.com/techreports/2006/HPL-2006-116.html) was a 2006 project for ocaml. See also [Ocaml and Emily in a Walnut](http://www.skyhunter.com/marcs/emilyWalnut.html).

See the [Programming Languages](https://github.com/dckc/awesome-ocap#programming-languages) section for pony, scala, scheme (racket), and more.

[CapnProto](https://capnproto.org/) can be used for cross-language interop within or between processes. Likewise, [the CapTP NPM package](https://www.npmjs.com/package/@agoric/captp) provides promise-based RPC via any connection that can send and receive JSON strings.
