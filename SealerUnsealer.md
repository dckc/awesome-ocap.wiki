A sealer and unsealer work a bit like public key cryptography conceptually.

One gives something to the sealer and it puts that into a box that only the corresponding unsealer can open.

They are an example of a rights amplification pattern that provides [[Synergy]].

Useful for passing objects through untrusted callers/objects/parties with out the latter gaining direct access to those passed objects.

## makeSealerUnsealer in Rholang

from [MultiSigRevVault.rho#L34-L56](https://github.com/rchain/rchain/blob/dev/casper/src/main/resources/MultiSigRevVault.rho#L34-L56)

```rholang
    contract MultiSigRevVault(@"makeSealerUnsealer", ret) = {
      new mapStore, sealer, unsealer in {
        mapStore!({}) |
        contract sealer(@value, retS) = {
          for (@map <- mapStore) {
            new box in {
              mapStore!(map.set(*box, value)) |
              retS!(*box)
            }
          }
        } |
        contract unsealer(@box, retU) = {
          for (@map <<- mapStore) {
            if (map.contains(box)) {
              retU!((true, map.get(box)))
            } else {
              retU!((false, "Invalid box"))
            }
          }
        } |
        ret!((*sealer, *unsealer))
      }
    } |
```

## References

 - [Sealers and Unsealers from E in a Walnut](http://wiki.erights.org/wiki/Walnut/Secure_Distributed_Computing/Capability_Patterns#Sealers_and_Unsealers)

todo: integrate caja version: https://github.com/googlearchive/caja/blob/1056be89dad487f9178d89f462fe5cb207c7e604/src/com/google/caja/ses/ejectorsGuardsTrademarks.js#L158-L186