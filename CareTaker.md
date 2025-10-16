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

[[JavaScript]]  provides [Proxy.revocable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Proxy/revocable). It's part of the [ECMAScript language specification](https://tc39.es/ecma262/multipage/reflection.html#sec-proxy.revocable) but if you were to implement it it would be something like:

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

### 🪄 Magic Links as CareTakers

Email [[Magic Link|Magic Links]] for login, password reset, and account verification are a widespread modern instance of the [[CareTaker]] pattern.

Each link is a **single-use bearer capability**:  
- created for a specific principal (user account),  
- valid for a short time window, and  
- consumed upon use.

Unlike generic bearer tokens, these are typically **purpose-bound** (“reset password,” “confirm email,” “sign in once”) and are **invalidated after redemption**, embodying the same discipline as a CareTaker that passes a message once and then vanishes.

These systems illustrate the same design motivation as CareTaker:  
**confine authority to one act, one subject, one moment.**


----

_As noted in [#14](https://github.com/dckc/awesome-ocap/issues/14), the js code is untested and somewhat incomplete, and an implementation in [[Rholang]] is complicated by lack of a spread operator to handle an arbitrary number of process arguments in a `for` construct._

```scala
new MakeRevokableForwarder in {
 2   contract MakeRevokableForwarder(target, ret) = {
 3     new port, kill, forwardFlag in {
 4       ret!(*port, *kill) |
 5       forwardFlag!(true) |
 6       contract port(msg) = {
 7         for (@status <- forwardFlag) {
 8           forwardFlag!(status) |
 9           match status { true => target!(*msg) }
10         }
11       } |
12       for (_ <- kill; _ <- forwardFlag) {
13         forwardFlag!(false)
14       }
15     }
16   }
17 }
```

## References

  - 2017: [Robust and compositional verification of object capability patterns](https://people.mpi-sws.org/~dreyer/papers/ocpl/paper.pdf)
  - 2003: [Paradigm regained: Abstraction mechanisms for access control](http://www.erights.org/talks/asian03/paradigm-revised.pdf). by Miller and Shapiro.
  - 1974-11: _Naming and Protection in Extendible Operating Systems_ by Redell
