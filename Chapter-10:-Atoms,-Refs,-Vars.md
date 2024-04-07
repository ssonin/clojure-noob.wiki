## Clojure Metaphysics
Metaphysics attempts to answer two basic questions in the broadest possible terms:
* What is there?
* What is it like?

The term _value_ is used often by Clojurists and it refers to a single irreducible unchanging unit or component in a larger system.
A value doesn’t change, but a _process_ can be applied to it to produce a new value.

This leads to a different conception of _identity_. Instead of understanding identity as inherent to a changing object, Clojure metaphysics construes identity as a succession of unchanging values produced by a process over time. _Names_ are used to designate identities. From this viewpoint, there’s no such thing as mutable state. Instead, state means the value of an identity at a point in time.

Values don’t act on each other. Change only occurs when:
1. a process generates a new value;
2. the identity is associated with the new value.

To handle this sort of change, Clojure uses _reference_ types. Reference types let you manage identities in Clojure.

## Atoms
_Atoms_ are a reference type that provides a way to manage shared, synchronous, independent state. You create an atom with `atom`, and can access its state with `deref/@`.
