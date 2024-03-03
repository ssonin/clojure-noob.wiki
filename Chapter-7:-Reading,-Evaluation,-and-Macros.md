## Homoiconicity
Programming languages require a compiler or interpreter for translating source code, which consists of Unicode characters, into something else: machine instructions, code in another programming language, etc. During this process, the compiler constructs an _abstract syntax tree_ (AST), which is a data structure that represents your program.

Clojure is _homoiconic_: it represents ASTs using lists, and you write textual representations of lists when you write Clojure code. Because the code you write represents data structures that you’re used to manipulating and the evaluator consumes those data structures, it’s easy to reason about how to programmatically modify your program. Macros are what allow you to perform those manipulations easily.

## Clojure evaluation process
The reader transforms text into Clojure data structures. Next, the macro expander transforms those data structures with macros, converting your custom syntax into syntactically valid data structures. Finally, those data structures get sent to the evaluator. The evaluator processes data structures based on their type: symbols are resolved to their referents; lists result in function, macro, or special form calls; and everything else evaluates to itself.

## Reader
### Reading
The reader converts the textual source code you save in a file or enter in the REPL into Clojure data structures. That text is really just a sequence of Unicode characters, but it’s meant to represent a combination of Clojure data structures. This textual representation of data structures is called a _reader form_.

Reading is discrete processes that starts when you type characters into the prompt and press enter. `read-string` function can be used to interact with the reader directly:
```clojure
(read-string "(+ 1 2)")
; => (+ 1 2)

(list? (read-string "(+ 1 2)"))
; => true
```

### Reader Macros
Reader macros are sets of rules for transforming text into data structures. They often allow you to represent data structures in more compact ways because they take an abbreviated reader form and expand it into a full form. They’re designated by macro characters, like `'` (the single quote), `#`, and `@`.

```clojure
(read-string "'(a b c)")
; => (quote (a b c))
```

## Evaluator
You can think of Clojure’s evaluator as a function that takes a data structure as an argument, processes the data structure using rules corresponding to the data structure’s type, and returns a result. To evaluate a symbol, Clojure looks up what the symbol refers to. To evaluate a list, Clojure looks at the first element of the list and calls a function, macro, or special form. Any other values (including strings, numbers, and keywords) simply evaluate to themselves.

### Symbols
Clojure uses symbols to name functions, macros, data, and anything else you can use. In general, Clojure resolves a symbol by:

1. Looking up whether the symbol names a special form. If it doesn’t...
2. Looking up whether the symbol corresponds to a local binding. If it doesn’t...
3. Trying to find a namespace mapping introduced by def. If it doesn’t...
4. Throwing an exception

### Lists
If the data structure is an empty list, it evaluates to an empty list. Otherwise, it is evaluated as a call to the first element in the list. The way the call is performed depends on the nature of that first element:
* Function calls: When performing a function call, each operand is fully evaluated and then passed to the function as an argument.
* Special forms: Special forms, e.g. `def`, `let`, `if`, `loop`, `fn`, `do`, and `recur`, don’t follow the same evaluation rules as normal functions.

## Macros
Macros give you a convenient way to manipulate lists before Clojure evaluates them. Macros are a lot like functions: they take arguments and return a value, just like a function would. They work on Clojure data structures, just like functions do. What makes them unique and powerful is the way they fit in to the evaluation process. They are executed in between the reader and the evaluator - so they can manipulate the data structures that the reader spits out and transform with those data structures before passing them to the evaluator.

### Macro vs function
1. Function calls always evaluate all of the arguments passed in, whereas when you call a macro, the operands are not evaluated.
2. The data structure returned by a function is not evaluated, but the data structure returned by a macro is.

### Syntactic abstraction and the -> macro
This
```clojure
(defn read-resource
  "Read a resource into a string"
  [path]
  (read-string (slurp (clojure.java.io/resource path))))
```
is equivalent to this:
```clojure
(defn read-resource
  [path]
  (-> path
      clojure.java.io/resource
      slurp
      read-string))
```