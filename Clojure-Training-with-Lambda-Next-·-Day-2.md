[Day 1](Clojure-Training-with-Lambda-Next-·-Day-1) / Day 2 / [Day 3](Clojure-Training-with-Lambda-Next-·-Day-3)

## Hands-on

* [Tron Bots Contest](https://github.com/cgrand/tron-geneva2013) continued

## Reference types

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