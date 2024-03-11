## Anatomy of a macro
Macro definitions look much like function definitions. They have a name, an optional document string, an argument list, and a body. The body will almost always return a list. Any function, macro, or special form can be used within the macro body. You can also use argument destructuring in macro definitions. You can also create multiple-arity macros. Macros are called in the exact same way as functions.
```clojure
(defmacro infix-2
  [[operand1 op operand2]]
  (list op operand1 operand2))

(infix (1 + 1))
; => 2

(macroexpand '(infix (1 + 1)))
; => (+ 1 1)
```

## Building lists for evaluation
Macro writing is all about building a list for Clojure to evaluate, and it requires to be extra careful about the difference between a _symbol_ and its _value_.
The following macro throws:
```clojure
 (defmacro my-print-whoopsie
  [expression]
  (list let [result expression]
        (list println result)
        result))
; => Can't take the value of a macro: #'clojure.core/let
```

The problems with the code above are:
1. An attempt to get the value that the symbol `let` refers to instead of returning its symbol. 
2. An attempt to get the value of `result`, which is unbound.
3. An attempt to get the value of `println` instead of returning its symbol.

There are several ways to obtain unevaluated symbols.

### Simple quoting
```clojure
(+ 1 2)
; => 3

(quote (+ 1 2))
; => (+ 1 2) 

'(+ 1 2)
; => (+ 1 2)
```

### Syntax quoting
Differences with _simple quoting_:
1. syntax quoting returns the _fully qualified_ symbols.
2. syntax quoting allows to unquote forms using `~`.
```clojure
'(+ 1 2)
; => (+ 1 2)

`(+ 1 2)
; => (clojure.core/+ 1 2)

`(+ 1 ~(inc 1))
; => (clojure.core/+ 1 2)
```

### Unquote splicing
_Unquote splicing_ unwraps a seqable data structure, placing its contents directly within the enclosing syntax-quoted data structure. When using syntax quoting if you merely unquote a list, what you get is the following:
```clojure
`(+ ~(list 1 2 3))
; => (clojure.core/+ (1 2 3))
```
Instead if you use unquote splicing, you get this:
```clojure
`(+ ~@(list 1 2 3))
; => (clojure.core/+ 1 2 3)
```

## Macro gotchas
### Variable capture
_Variable capture_ occurs when a macro introduces a binding that, unknown to the macro’s user, eclipses an existing binding:
```clojure
(def message "Good job!")
(defmacro with-mischief
  [& stuff-to-do]
  `(let [message "Oh, big deal!"]
     ~@stuff-to-do))

(with-mischief
  (println "Here's how I feel about that thing you did: " message))
; Exception: Can't let qualified name: user/message
```

To fix the exception the `gensym` function can be used. It produces unique symbols on each successive call:
```clojure
(defmacro without-mischief
  [& stuff-to-do]
  (let [macro-message (gensym 'message)]
    `(let [~macro-message "Oh, big deal!"]
       ~@stuff-to-do
       (println "I still need to say: " ~macro-message))))
```

_Auto-gensym_ is a more concise and convenient way to use `gensym`:
```clojure
`(let [name# "Oioi"] name#)
; => (clojure.core/let [name__2517__auto__ "Oioi"] name__2517__auto__)
```

### Double evaluation
_Double evaluation_ occurs when a form passed to a macro as an argument gets evaluated more than once:
```clojure
(defmacro report
  [to-try]
  `(if ~to-try
     (println (quote ~to-try) "was successful:" ~to-try)
     (println (quote ~to-try) "was not successful:" ~to-try)))
```

In the example abouve to-try is evaluated twice. Instead it should be placed in a `let` expression, so that it's only evaluated once and the result is bound to an auto-gensym’d symbol:
```clojure
(defmacro report
  [to-try]
  `(let [result# ~to-try]
     (if result#
       (println (quote ~to-try) "was successful:" result#)
       (println (quote ~to-try) "was not successful:" result#))))
```

### Macro infection
Another subtle pitfall of using macros is that you can end up having to write more and more of them to get anything done. This is a consequence of the fact that macro expansion happens before evaluation.
