[Day 1](Clojure-Training-with-Lambda-Next-·-Day-1) / Day 2 / [Day 3](Clojure-Training-with-Lambda-Next-·-Day-3)

## Hands-on

* Tron Bots contest continued

## Reference types

```
(def a (atom []))
(= (deref a) @a)
(defn sleepy-conj [v x t] (println "v x t:" v x t) (Thread/sleep t) (conj v x))
(future (swap! a sleepy-conj :sleepy 10000))
(swap! a conj :awake)
@a
```