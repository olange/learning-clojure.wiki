[Day 1](Clojure-Training-with-Lambda-Next-·-Day-1) / Day 2 / [Day 3](Clojure-Training-with-Lambda-Next-·-Day-3)

## Hands-on

* [Tron Bots Contest](https://github.com/cgrand/tron-geneva2013) continued

## Reference types

The Uniform update model: (updating-fn main-value pure-fn)

### Atoms

```
(def a (atom []))
(= (deref a) @a)
(defn sleepy-conj [v x t] (println "v x t:" v x t) (Thread/sleep t) (conj v x))
(future (swap! a sleepy-conj :sleepy 10000))
(swap! a conj :awake)
@a
```

```
(def a (atom []))
(def b [1])
(reset! a b) => [1]
(compare-and-set! a b [101]) => true
@a => [101]
```

### Agents

Non-blocking updates. 

```
(def a (agent []))
(send a conj 13)
@a
```

All the actions sent to an agent are guaranteed to be executed in the order they are sent.

```
(def a (agent []))
(send a sleepy-conj 13 2000)
(send a conj :awake)
@a
```

You spend your days in `spend`, unless the action is doing IO. When the action takes more time, use the `send-off` thread pool.

```
(def a (agent []))
(send a sleepy-conj :sleepy 2000)
(send a conj :awake)
(send-off a sleepy-conj :long-computation 20000)
@a
```

* `*agent*` _this is bound to «me» in an agent_
* `await` / `await-for`
* `shutdown-agents`

Exception handling

```
(def a (agent []))
(send a inc)
@a => []
(send a conj :awake) => returns the exception of previous erroneous action
@a => []
(agent-errors a)
(restart-agent a [])
@a => []
```

There are options on agent to define its behavior in front of errors

* `(def a (agent [] :error-mode :continue)))`
* `(def a (agent [] :error-handler #(println "EEP" %&)))` _:error-mode :continue is implicit in this case_

***
