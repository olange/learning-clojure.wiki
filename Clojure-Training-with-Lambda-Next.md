21-23.10.2013 in Geneva, with Christophe Grand and Edmund Jackson.

Live-REPL session: Edmund typing in Emacs, evaluating expressions, Christophe and Edmund discussing the results.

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