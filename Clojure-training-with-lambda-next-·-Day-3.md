[Day 1](Clojure-Training-with-Lambda-Next-·-Day-1) / [Day 2](Clojure-Training-with-Lambda-Next-·-Day-2) / Day 3

## Protocols

Interfaces from Java. Single dispatch on type of 1st arg. Open. Can extend existing classes to existing protocols. Wrappers screw up value. Protocols dispatch, not wrap.

Protocols should be internal to libraries. NOT API. Protocols are not for consumers (callers). Somehow a low-level feature. «I would not design around this functionality» says Christophe.

```
(defprotocol Drinkable
  ;; these functions will be defined in the current namespace
  (drink [x] [x how-fast] "Drink the thing")  ;; multiple signatures
  (refill [x])
)

(extend-protocol
    Drinkable  ;; the protocol we are extending
  String       ;; can we drink a String? :o)
  (drink
  	([x] :this-string-is-not-that-tasty)
    ([x how-fast] :even-worse-at-speed))
  (refill [x] (str x x))

  nil
  (drink
  	([x] nil)
    ([x how-fast] nil))
  (refill [x] []))

(drink "coffee")
(drink "coffee" :in-a-hurry)
(refill "coffee")
```

Protocols should extend classes only, not other interfaces. If a class extends many protocols, you can also write it from the class point of view (under the hood, `extend-protocol` and `extend-type` use both `extend`):

```
(extend-type String
  Protocol1
  ...
  Protocol2
  ...)
```


