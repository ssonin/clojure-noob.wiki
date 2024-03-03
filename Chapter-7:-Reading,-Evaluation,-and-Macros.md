Programming languages require a compiler or interpreter for translating source code, which consists of Unicode characters, into something else: machine instructions, code in another programming language, etc. During this process, the compiler constructs an _abstract syntax tree_ (AST), which is a data structure that represents your program.

Clojure is _homoiconic_: it represents ASTs using lists, and you write textual representations of lists when you write Clojure code. Because the code you write represents data structures that you’re used to manipulating and the evaluator consumes those data structures, it’s easy to reason about how to programmatically modify your program. Macros are what allow you to perform those manipulations easily.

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