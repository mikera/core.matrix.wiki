Central to *core.matrix* design is the concept of the *multi-dimensional* array. This is an *abstraction* that describes values that have the following key properties:

 - **dimensionality** - every array has a fixed number of dimensions (zero or greater).
 - **shape** - for each dimension, the array has a integer size in terms of number of elements along each dimension. Collectively these sizes are the *shape* of the array.
 - **elements** - for every combination of valid positions along each dimension, there is an element that can be accessed (read) from the array

That is, in essence, all that is needed to qualify as an array! So any object that is able to satisfy these properties can potentially be considered or operate as a *core.matrix* array.

There are however some subtleties that need need some consideration. The rest of this page describes these concepts

### Mutable arrays 

Some arrays can be `mutable`, in the sense that aspects of the array can be changed (usually only elements can be changed, but in some cases the shape and dimensionality could also be modified).

Mutability is generally discouraged in Clojure, but in some cases it may be necessary to achieve maximum performance. Hence *core.matrix* allows implementations to provide mutable array instances.

An example of a mutable array supported by *core.matrix* is a Java array. These can be modified by *core.matrix* functions such as `mset!`. (As a convention, *core.matrix* functions that cause side effects such as array mutation end with a `!`).

```clojure
(def a (object-array [1 2 3]))

(esum a)                 ;; sum of elements
;; => 6

(mset! a 0 10)           ;; set an element of a
a
;; => [10, 2, 3]         ;; note: first element has changed

(esum a) 
;; => 15                 ;; sum of elements
```
