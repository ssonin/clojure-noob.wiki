# Storing Objects with def
When you give Clojure a symbol like map:
* it finds the corresponding **var** in the current namespace, 
* gets a **shelf** address, 
* and retrieves an object from that shelf for you - in this case, the function that map refers to.
If you want to just use the symbol itself, and not the thing it refers to, you have to quote it. Quoting any Clojure form tells Clojure not to evaluate it but to treat it as data.
`
(def great-books ["East of Eden" "The Glass Bead Game"])
; => #'user/great-books

great-books
; => ["East of Eden" "The Glass Bead Game"]
`