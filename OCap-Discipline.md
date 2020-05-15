A _capability_ is a reference to an object and represents authority to invoke methods on the object. The key to supporting dynamic code execution without vulnerability is _object capability discipline_, which consists of:

<dl>
<dt>Memory safety and encapsulation</dt>
<dd>There is no way to get a reference to an object except by creating one or being given one at creation or via a message; no casting integers to pointers, for example.

From outside an object, there is no way to access the internal state of the object without the object’s consent (where consent is expressed by responding to messages).</dd>

<dt>Primitive effects only via references</dt>
<dd>The only way an object can affect the world outside itself is via references to other objects. All primitives for interacting with the external world are embodied by primitive objects and anything globally accessible is immutable data. There is no open(filename) function in the global namespace, nor can such a function be imported. The runtime passes all such objects to an entrypoint, which then explicitly delegates to other objects.</dd>
</dl>

_excerpted from [Intro to Monte](https://monte.readthedocs.io/en/latest/intro.html#object-capability-discipline)_

[[Rholang]] enforces OCap Discipline, as does the SES [[JavaScript]] dialect.

## References
 - 2006-05: Miller, M.S.: [Robust Composition: Towards a Unified Approach to Access Control and Concurrency Control](http://erights.org/talks/thesis/index.html). PhD thesis, Johns Hopkins University, Baltimore, Maryland, USA
   - See also [a history of E’s ideas](http://www.erights.org/history/index.html).
