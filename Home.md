Welcome Visitors!

Let's build a [Pattern Language](https://wiki.c2.com/?PatternLanguage) for object capability (ocap) patterns, especially their use in secure [[JavaScript]] and [[Rholang]].

  - [[CareTaker]]
  - [[SealerUnsealer]]
  - [[PetNames]]
  - [[NotaryInspector]]
  - [[CoatCheck]]

[E in a Walnut](http://wiki.erights.org/wiki/Category:Walnut) by Marc Stiegler in 2000 is one of the earliest and best works containing a selection of [ocap patterns](http://wiki.erights.org/wiki/Walnut/Secure_Distributed_Computing/Capability_Patterns).

The [A Rholang tutorial](https://github.com/rchain/rchain/blob/master/docs/rholang/rholangtut.md) by Mike Stay and the rchain core team in 2018 shows how to use several of them in [[Rholang]].

## What about [my langauge]?

If your language has memory safety and encapsulation, and you can keep the global namespace to immutable data, you should be able to use object capability discipline.

 - [[DisciplinedPython]] is a convention for using ocap discipline in python.
 - [[PonyLanguage]] ...
 - recent guile work?
   - Reese showed how to do it in scheme long ago
 - [[Monte]] is another ocap language in the tradition of E and python.
 - that scala thing...
 - [[JoeE]] shows how to do it in Java, though it has gone fallow
 - Emily for ocaml...

[CapnProto](https://capnproto.org/) can be used for cross-language interop within or between processes. Likewise, [CapTP](https://www.npmjs.com/package/@agoric/captp) goes between vats.
