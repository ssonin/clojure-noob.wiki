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

To handle this sort of change, Clojure uses _reference_ types. Clojure is a practical language that recognises the occasional need to maintain a persistent reference to a changing value and provides 4 distinct mechanisms for doing so in a controlled manner:
* Atoms
* Refs
* Vars
* Agents

## Atoms
_Atoms_ are a reference type that provides a way to manage shared, synchronous, independent state. You create an atom with `atom`, and can access its state with `deref/@`. To change the value of an atom, you can use `swap!`. Changes to atoms are always free of race conditions.

As with all reference types, the intended use of atom is to hold one of Clojure’s immutable data structures. You change the value by applying a function to the old value. This is done in an atomic manner by `swap!`. Internally, `swap!` reads the current value, applies the function to it, and attempts to `compare-and-set!` it in. Since another thread may have changed the value in the intervening time, it may have to retry, and does so in a spin loop. The net effect is that the value will always be the result of the application of the supplied function to a current value, atomically. However, because the function might be called multiple times, it must be free of side effects.

To update the atom without checking its current state `reset!` function can be used.

Atoms are an efficient way to represent some state that will never need to be coordinated with any other, and for which you wish to make synchronous changes (unlike agents, which are similarly independent but asynchronous). A typical usage might be for memoization:
```clojure
(defn memoize [f]
  (let [mem (atom {})]
    (fn [& args]
      (if-let [e (find @mem args)]
        (val e)
        (let [ret (apply f args)]
          (swap! mem assoc args ret)
          ret)))))

(defn fib [n]
  (if (<= n 1)
    n
    (+ (fib (dec n)) (fib (- n 2)))))

(time (fib 35))
; user=> "Elapsed time: 941.445 msecs"

(def fib (memoize fib))

(time (fib 35))

; user=> "Elapsed time: 0.044 msecs"
```

### Watches
A _watch_ is a function that takes four arguments:
* a key
* the reference being watched
* its previous state
* its new state

You can register a watch with `add-watch` function. Any number of watches can be added to a reference type.

### Validators
_Validators_ let you specify what states are allowable for a reference. When you add a validator to a reference, the reference is modified so that, whenever it’s updated, it will call this validator with the value returned from the update function as its argument. If the validator fails by returning false or throwing an exception, the reference won’t change to point to the new value.

You can attach a validator during atom creation:
```clojure
(def cell
  (atom
    {:width 10 :height 20}
    :validator (fn [{:keys [width]}] (< width 100))))

(swap! cell update-in [:width] 30)

; user=> Invalid reference state
```

## Refs
_Refs_ (transactional references) ensure safe _shared_ use of mutable storage locations via a [software transactional memory](https://en.wikipedia.org/wiki/Software_transactional_memory) system. Refs are bound to a single storage location for their lifetime, and only allow mutation of that location to occur within a transaction. Clojure transactions ensure that all actions on Refs are atomic, consistent, and isolated. Atomic means that every change to Refs made within a transaction occurs or none do. Consistent means that each new value can be checked with a validator function before allowing the transaction to commit. Isolated means that no transaction sees the effects of any other transaction while it is running. Another feature common to STMs is that, should a transaction have a conflict while running, it is automatically retried.

You modify refs using `alter`, and you must use `alter` within a transaction. `dosync` initiates a transaction and defines its extent; you put all transaction operations in its body.

## Vars
_Vars_ provide a mechanism to refer to a mutable storage location that can be dynamically rebound (to a new storage location) on a per-thread basis. Every Var can (but needn’t) have a root binding, which is a binding that is shared by all threads that do not have a per-thread binding. Thus, the value of a Var is the value of its per-thread binding, or, if it is not bound in the thread requesting the value, the value of the root binding, if any.
The special form `def` creates (and [interns](https://clojure.org/reference/vars#interning)) a Var. If the Var did not already exist and no initial value is supplied, the var is unbound:
```clojure
user=> (def x)
#'user/x
user=> x
#object[clojure.lang.Var$Unbound 0x14008db3 "Unbound: #'user/x"]
```

By default Vars are static, but can be marked as dynamic to allow per-thread bindings via the macro `binding`. Within each thread they obey a stack discipline:
```clojure
user=> (def ^:dynamic x 1)
user=> (def ^:dynamic y 1)
user=> (+ x y)
2

user=> (binding [x 2 y 3]
         (+ x y))
5

user=> (+ x y)
2
```
Bindings created with `binding` cannot be seen by any other thread.

### Binding conveyance
Some Clojure concurrency functions provide _binding conveyance_, which allows the current set of dynamic bindings to be conveyed to another thread for the purpose of continuing work asynchronously with the same environment. This functionality is provided by [future](https://clojure.github.io/clojure/clojure.core-api.html#clojure.core/future), [send](https://clojure.github.io/clojure/clojure.core-api.html#clojure.core/send), [send-off](https://clojure.github.io/clojure/clojure.core-api.html#clojure.core/send-off), and [pmap](https://clojure.github.io/clojure/clojure.core-api.html#clojure.core/pmap).
```clojure
(def ^:dynamic *num* 1)
(binding [*num* 2] (future (println *num*)))
;; prints "2", not "1"
```

### (set! var-symbol expr)
Assignment special form `set!` allows to set dynamic vars that have been bound. The value of the var’s current thread binding is set to the value of `expr`. Currently, it is an error to attempt to set the root binding of a var using `set!`, i.e. var assignments are thread-local. In all cases the value of `expr` is returned.

### Altering the Var Root
When you create a new var, the initial value that you supply is its _root_:
```clojure
(def power-source "hair")
```

`(alter-var-root v f & args)` function _permanently_ modifies the root of a var by applying `f` to its current value plus any args.

`(with-redefs bindings & body)` function _temporarily_ redefines a var while executing the `body`. Because it has has such far-reaching effects, it should only be used during testing.
