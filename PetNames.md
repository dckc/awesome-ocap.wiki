[Zooko's triangle](https://en.wikipedia.org/wiki/Zooko%27s_triangle) says we can have at most two of three properties we want for names of participants in a network protocol:

 - **Human-meaningful**: Meaningful and memorable (low-entropy) names are provided to the users.
 - **Secure**: The amount of damage a malicious entity can inflict on the system should be as low as possible.
 - **Decentralized**: Names correctly resolve to their respective entities without the use of a central authority or service.

Though it may not be possible for any single namespace to have all three properties,
_petname systems_ do embody all three properties.

**Keys** lie at the heart of the security properties of the petname system. A key is a
globally unique, unforgeable designator of some specific entity. 

**Nicknames** can be used to assist in discovery of keys, and for help in selecting a
petname. Nicknames are chosen by the owners of keys in hopes of creating a
distinctive, if not unique, mapping from the memorable nickname to the key. 

**Petnames** are our private bidirectional references to keys. There are many dogs
named Rover, but for the owner of a dog with the petname Rover, there is one
specific Rover to whom the name refers.


## Issues
 - [\[contact\] is on \[platform\] \- anti\-pattern? · Issue \#89 · dckc/madmode\-blog](https://github.com/dckc/madmode-blog/issues/89)
 - [does directory\.rho implement the PetNames ocap pattern? · Issue \#4 · rchain\-community/rho\-bot](https://github.com/rchain-community/rho-bot/issues/4)

## References

 - 2026: [Containing AI Agents: The Endo Familiar Demo](https://dcfoundation.io/containing-ai-agents-the-endo-familiar-demo/) DCF
   - `@endo/daemon` 2.x releases: [2.0.0](https://github.com/endojs/endo/blob/master/packages/daemon/CHANGELOG.md#200-2024-02-23) 2024-02 thru [2.3.0](https://github.com/endojs/endo/blob/master/packages/daemon/CHANGELOG.md#230-2024-05-07) 2024-05 and so on
 - 2022: [Petnames: A humane approach to secure, decentralized naming](https://files.spritely.institute/papers/petnames.html) by Christine Lemmer-Webber, Mark S. Miller, Zachary Larson, Kate Sills, Eli Yaacoby
 - 2005: [Petname Tool: Enabling web site recognition using the existing SSL infrastructure](https://www.w3.org/2005/Security/usability-ws/papers/02-hp-petname/) by Tyler Close
 - 2005: [Petname Systems](https://www.hpl.hp.com/techreports/2005/HPL-2005-148.pdf) by Marc Stiegler 
 - [PetName Markup Language](http://www.erights.org/elib/capability/pnml.html)
 - 2000: [Petnames and Forgery among partially trusted participants](http://wiki.erights.org/wiki/Walnut/Secure_Distributed_Computing/Capability_Patterns#Petnames_and_Forgery_among_partially_trusted_participants) in [E in a Walnut](http://wiki.erights.org/wiki/Category:Walnut)


