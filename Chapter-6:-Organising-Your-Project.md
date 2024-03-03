## Storing Objects with `def`
When you give Clojure a symbol like map:
* it finds the corresponding _var_ in the current namespace, 
* gets a _shelf_ address, 
* and retrieves an object from that shelf for you - in this case, the function that map refers to.

If you want to just use the symbol itself, and not the thing it refers to, you have to quote it. Quoting any Clojure form tells Clojure not to evaluate it but to treat it as data.
```clojure
➊ inc
; => #<core$inc clojure.core$inc@30132014>

➋ 'inc
; => inc
```

The primary tool in Clojure for storing objects is `def`:
```clojure
(def great-books ["East of Eden" "The Glass Bead Game"])
; => #'user/great-books

great-books
; => ["East of Eden" "The Glass Bead Game"]
```

This process is called _interning_ a var and it tells Clojure to:
1. Update the current namespace’s map with the association between `great-books` and the var.
2. Find a free storage shelf.
3. Store `["East of Eden" "The Glass Bead Game"]` on the shelf.
4. Write the address of the shelf on the var.
5. Return the var (in this case, `#'user/great-books`).

You can interact with a namespace’s map of symbols-to-interned-vars using `ns-interns`.
```clojure
(ns-interns *ns*)
; => {great-books #'user/great-books}

(get (ns-interns *ns*) 'great-books)
; => #'user/great-books
```

`#'user/great-books` is the reader form of a var. We can deref vars to get the objects they point to:
```clojure
(deref #'user/great-books)
; => ["East of Eden" "The Glass Bead Game"]
```

## Creating and Switching to Namespaces

### create
`create-ns` takes a symbol, creates a namespace with that name if it doesn’t exist already, and returns the namespace:
```clojure
user=> (create-ns 'cheese.taxonomy)
; => #<Namespace cheese.taxonomy>
```
`in-ns` creates the namespace if it doesn’t exist and switches to it:
```clojure
user=> (in-ns 'cheese.analysis)
; => #<Namespace cheese.analysis>
```

### refer
You can refer to objects in other namespaces by using the fully qualified name. Calling `refer` with a namespace symbol lets you refer to the corresponding namespace’s objects without having to use fully qualified symbols. It does this by updating the current namespace’s symbol/object map.
When you call `refer`, you can also pass it the filters `:only`, `:exclude`, and `:rename`. As the names imply, `:only` and `:exclude` restrict which symbol/var mappings get merged into the current namespace’s ns-map. `:rename` lets you use different symbols for the vars being merged in.
The REPL automatically refers clojure.core within the user namespace. You can make your life easier by evaluating `(clojure.core/refer-clojure)` when you create a new namespace

### private functions
Clojure allows you to define private functions using `defn-`.

### alias
alias lets you shorten a namespace name for using fully qualified symbols:
```clojure
cheese.analysis=> (clojure.core/alias 'taxonomy 'cheese.taxonomy)
cheese.analysis=> taxonomy/bries
; => ["Wisconsin" "Somerset" "Brie de Meaux" "Brie de Melun"]
```

## Requiring and Using Namespaces

### require
`require` takes a symbol designating a namespace and ensures that the namespace exists and is ready to be used.
The details of `require` are actually a bit complicated, but for practical purposes you can think of require as telling Clojure the following:
1. Do nothing if you’ve already called require with this symbol.
2. Otherwise, find the file that correspdonds to this symbol
3. Read and evaluate the contents of that file. Clojure expects the file to declare a namespace corresponding to its path.

`require` also lets you alias a namespace when you require it, using `:as` or `alias`. This:
```clojure
(require '[the-divine-cheese-code.visualization.svg :as svg])
```
is equivalent to this:
```clojure
(require 'the-divine-cheese-code.visualization.svg)
(alias 'svg 'the-divine-cheese-code.visualization.svg)
```

### use
Clojure provides another shortcut. Instead of calling `require` and `refer` separately, the function `use` does both. It’s frowned upon to use `use` in production code however. You can alias a namespace with use just like you can with require:
```clojure
(use '[the-divine-cheese-code.visualization.svg :as svg])
```

### ns
`in-ns`, `refer`, `alias`, `require`, and `use` are most often used when you’re playing in the REPL. In your source code files, you’ll typically use the `ns` macro because it allows you to use the tools described so far succinctly and provides other useful functionality.
There are six possible kinds of _references_ within `ns`:
* `(:refer-clojure)`
* `(:require)`
* `(:use)`
* `(:import)`
* `(:load)`
* `(:gen-class)`

`(:require)` works a lot like the `require` function (notice that quoting a symbol is not required):
```clojure
(ns the-divine-cheese-code.core
  (:require the-divine-cheese-code.visualization.svg))
```

Require multiple libraries:
```clojure
(ns the-divine-cheese-code.core
  (:require [the-divine-cheese-code.visualization.svg :as svg]
            [clojure.java.browse :as browse]))
```

One difference between the `(:require)` reference and the `require` function is that the reference also allows you to refer names:
```clojure
(ns the-divine-cheese-code.core
  (:require [the-divine-cheese-code.visualization.svg :refer [points]]))
```

You can also refer all symbols:
```clojure
(ns the-divine-cheese-code.core
  (:require [the-divine-cheese-code.visualization.svg :refer :all]))
```