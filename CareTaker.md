Once a person / object / process has a capability, it can always delegate by sending it to someone else. The _caretaker_ pattern lets us grant access but then revoke it later.

As given [in E](http://wiki.erights.org/wiki/Walnut/Secure_Distributed_Computing/Capability_Patterns#Revocable_Capabilities), it's just a handful of lines of code:

```E
def revocableCapabilityMaker(baseCapableObject)  {
     var capableObject := baseCapableObject
     def forwarder {
         to revoke() {capableObject := null}
         match [verb, args] {E.call(capableObject, verb, args)}
     }
     return forwarder
}
```

a translation to [[JavaScript]] uses [proxies](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy):

```js
function revocableCapabilityMaker(baseCapableObject)  {
  let capableObject = baseCapableObject;
  function revoke() { capableObject = null; }
  const proxy = new Proxy(baseCapableObject, {
    get(_obj, prop) { return capableObject[prop] }
  });
  return harden({ proxy, revoke });
}
```

_As noted in [#14](https://github.com/dckc/awesome-ocap/issues/14), the js code is untested and somewhat incomplete, and an implementation in [[Rholang]] is complicated by lack of a spread operator to handle an arbitrary number of process arguments in a `for` construct._

## References

  - 2017: [Robust and compositional verification of object capability patterns](https://people.mpi-sws.org/~dreyer/papers/ocpl/paper.pdf)
  - 2003: [Paradigm regained: Abstraction mechanisms for access control](http://www.erights.org/talks/asian03/paradigm-revised.pdf). by Miller and Shapiro.
  - 1974-11: _Naming and Protection in Extendible Operating Systems_ by Redell
