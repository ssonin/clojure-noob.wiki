## Concurrency and Parallelism Concepts
_Concurrency_ refers to managing more than one task at the same time.

_Parallelism_ refers to executing more than one task at the same time. Parallelism is a subclass of concurrency: before you execute multiple tasks simultaneously, you first have to manage multiple tasks.

## Futures, delays, and promises
Futures, delays, and promises allow to separate:
* task definition
* task execution
* requiring the result.

### Futures
`future` yields a future object that will invoke the body in another thread, and will cache the result. Requesting a future’s result is called _dereferencing_ the future is done with either the `deref` function or the `@` reader macro. If the computation has not yet finished, calls to `deref/@` will block, unless the variant of `deref` with timeout is used.
```clojure
(let [result (future (Thread/sleep 3000)
                     (+ 1 1))]
  (println "The result is: " @result)
  (println "It will be at least 3 seconds before I print"))
; => The result is: 2
; => It will be at least 3 seconds before I print
```

### Delays
`delay` yields a Delay object that will invoke the body only the first time it is forced (with `force` or `deref/@`), and will cache the result and return it on all subsequent force calls. It allows to define a task without having to execute it or require the result immediately.

One way you can use a delay is to fire off a statement the first time one future out of a group of related futures finishes.
```clojure
(def gimli-headshots ["serious.jpg" "fun.jpg" "playful.jpg"])
(defn email-user
  [email-address]
  (println "Sending headshot notification to" email-address))
(defn upload-document
  "Needs to be implemented"
  [headshot]
  true)
(let [notify (delay ➊(email-user "and-my-axe@gmail.com"))]
  (doseq [headshot gimli-headshots]
    (future (upload-document headshot)
            (force notify))))
```

### Promises
`promise` returns a promise object that can be read with `deref/@`, and set, once only, with `deliver`. It allows to express that a result is required without having to define the task that should produce it or when that task should run.
```clojure
(def my-promise (promise))
(deliver my-promise (+ 1 2))
@my-promise
; => 3
```