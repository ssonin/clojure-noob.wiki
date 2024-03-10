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
When using syntax quoting if you merely unquote a list, what you get is the following:
```clojure
`(+ ~(list 1 2 3))
; => (clojure.core/+ (1 2 3))
```
Instead if you use unquote splicing, you get this:
```clojure
`(+ ~@(list 1 2 3))
; => (clojure.core/+ 1 2 3)
```

The following macro throws:
```clojure
(defmacro code-critic
  [bad good]
  `(do ~(map #(apply criticize-code %)
             [["Great squid of Madrid, this is bad code:" bad]
              ["Sweet gorilla of Manila, this is good code:" good]])))

(code-critic (1 + 1) (+ 1 1))
; => NullPointerException
```