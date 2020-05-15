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

an **untested!** translation to [[JavaScript]] uses [proxies](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy):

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

Implementation in [[Rholang]] is complicated by lack of a spread operator to handle an arbitrary number of process arguments in a `for` construct.

refs:
  - 2018: [A Rholang tutorial · rchain/rchain](https://github.com/rchain/rchain/blob/master/docs/rholang/rholangtut.md)
  - 2017: [Robust and compositional verification of object capability patterns](https://people.mpi-sws.org/~dreyer/papers/ocpl/paper.pdf)