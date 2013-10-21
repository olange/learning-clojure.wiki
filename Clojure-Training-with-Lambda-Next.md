21-23.10.2013 in Geneva, with Christophe Grand and Edmund Jackson.

Live-REPL session: Edmund typing in Emacs, evaluating expressions, Christophe and Edmund discussing the results. Christophe typing in Eclipse, evaluating expressions, discussing the results.

# Day 1

## Datastructures

### Fundamentals

* Vectors: IFn, get, nth, assoc _associative_
* Lists: first, rest, nthrest _mainly used for code as data_
* Maps: IFn, get, assoc, keyword (:c {:a 1 :b 2} -> faster access)
* Keywords: namespace
* Sets: IFn, contains? _unordered; contains? _

### Accessing

* (:k {...})       ;; faster
* (get {...} :k)   ;; generic, but slow
* ({...} :k)       ;; Function-like
* contains? _key_  ;; works for sets, maps, vectors... but checks for the keys (watch out when using vectors)
* some _fn_ _struct_        ;; works for sets, maps, vectors

### Manipulating

* get-in
* assoc-in
* update-in
* fnil
* conj _preserves data structure_
* (conj (sorted-set 10 -10 20 3) -100)
* disj 
* dissoc 
* pop _there is no push, conj is the new push_
* (subseq (sorted-set 10 -10 20 3) > 10 <15) _also works on maps_
* (rsubseq (sorted-set 10 -10 20 3) >= -10 < 15) _also works on maps_
* sorted-set-by / compare _compare calls the default comparator for the underlying datatype_
* (sorted-set-by (fn [x y] (- (compare x y))) [2013 10 5] [2012 01 01] [2010 12 05])
* subvec _cheap creation, view on the original vector, but changing it requires copying_ 

## Functions and branching

* fn/defn/#()
* apply
* (-> "(+ %1 %2)" read-string eval)
* (boolean (Boolean. false)) _beware the ill-behaved `Boolean.` Java constructor)_
* if :then :else _the only true branching form available in Clojure, all others are macros built on top of it_
* when _comes with an implicit do; prefered to if without else_
* (and _test expr_ _return expr_) _`and` returns the last expression if it evaluates to true, but this is uneasy to grasp_
* (cond _test expr_ _result_ :else :default)
* (macroexpand-1 '(and a b))

## Lexical scoping

* let
* (let [a 42] (let [a 430] a)) _nested scope; the nearest one wins_
* (let [b 42] (fn [a] (*b a))) _the compiler captures the links to the function's environment variable an expression is refering to; Clojure does *flat closure*; have a look at [LISP in small pieces](http://en.wikipedia.org/wiki/Lisp_in_Small_Pieces) / [Principes d'implémentation de Scheme et LISP](http://paracamplus.com/?CGIRunMode=book&urn=Cours/LiSP/4) is the second edition_

## Statements do / loop

* loop: don't use it

## Sequences, map and reduce

* (seq [1 2 3 4]) _sequential view on the collection_
* (seq [] / {} / "") _seq of an empty collection returns nil_
* a convention in the language: if the collection comes first, like in `conj`, it is an operation that is specific to and will preserve that datatype; sequences functions, like `cons` or `map`, take the collection last and always return a sequence
* resultset-seq / iterator-seq _the first one turns a JDBC-resultset into a sequence; the second one any iterator; both fill the gaps between Java and Clojure worlds_
* empty? _same as (not (seq coll))_
* (if-let \[\[ x & xs ] (seq [1 2 3])] ...) => _x: 1, xs: (2 3)_
* destructuring does not need to match the length of the collection: can be shorter than the collection or longer; variable receives nil if no matching value
* (let \[\[\[a b] [c d]] \[\[0 1] [2 3]]] [a b c d]) => [0 1 2 3]
* (let [{:keys [fname lname mname] :as m :or {mname "-"}} {:fname "Edmund" :lname "Jackson" }] [fname lname mname]) => ["Edmund" "Jackson" "-"]
* (let [{:strs [fname lname mname]} {"fname" "Edmund" "lname" "Jackson"}] [fname lname mname]) => ["Edmund" "Jackson" nil]
* (let [{f "fname" l "lname"} {"fname" "Edmund" "lname" "Jackson"}] [f l]) => ["Edmund" "Jackson"]