This Wiki page provides a quick introduction to get started with core.matrix, and an overview of key features.

### 1. Adding the core.matrix dependency

First task is to ensure that `core.matrix` is available in your project. The simplest way is to include it as a dependency from Clojars using either Leiningen or Maven. The latest dependency information is:

[![Clojars Project](http://clojars.org/net.mikera/core.matrix/latest-version.svg)](http://clojars.org/net.mikera/core.matrix)

### 2. Use or require the `clojure.core.matrix` API namespace

The majority for the `core.matrix` API is provided as functions in the `clojure.core.matrix` namespace. You can either `use` or `require` this namespace. If requiring, the usual convention is to use the alias `m` so that functions can be accesses as `m/add` etc. However for the purposes of this guide we will `use` the namespace at the REPL as follows:

```clojure
(use 'clojure.core.matrix)
```

### 3. Using API functions with Clojure vectors

### 4. Using the `:vectorz` implementation

Clojure vectors are versatile but may not be the best choice in all circumstances - you can get much better performance from specialised `core.matrix` implementations. 

A good alternative for fast vector / matrix maths when you still want to stick to reliable pure-JVM code is the `vectorz-clj` implementation. You can add it as a dependency to your project as follows:

[![Clojars Project](http://clojars.org/net.mikera/vectorz-clj/latest-version.svg)](http://clojars.org/net.mikera/vectorz-clj)

With the dependency added, it is possible to swith to the `:vectorz` implementation with a single command:

```clojure
(set-current-implementation :vectorz)
```

After switching the current implementation, core.matrix API functions will default to using `:vectorz` arrays. You can see this as follows:

```clojure
(def v (array [1 2 3]))
v 
;; => #vectorz/vector [1.0,2.0,3.0]

(class v)
;; => mikera.vectorz.Vector

(def m (array [[1 -1 2] [-1 0 3]]))
m
;; #vectorz/matrix [[1.0,-1.0,2.0],[-1.0,0.0,3.0]]

(class m)
;; => mikera.matrixx.Matrix

(mmul m v)
;; => #vectorz/vector [5.0,8.0]

```

There are a few interesting things to note here:

- Although we provided `Long` numeric values to the `array` function, Vectorz has converted these to double values. This is a feature of Vectorz - it always performs double-precision calculations so numerical values are converted during array construction. This enables greater efficiency by consistent use of `double` primitives within the library.
- The `array` function now produces `:vectorz` objects by default, in this case instances of the class `mikera.vectorz.Vector` and `mikera.matrixx.Matrix`. Note that the implementation is "smart" and returns the right class for the shape of array requested.
- The `:vectorz` objects are printed as tagged Clojure literals. This is a feature of `vectorz-clj` to make it easier to print and read array objects
- The `mmul` function works normally on `:vectorz` objects. It returns a vector result as expected, that is also a `:vectorz` object.

Note that is is usually possible to mix parameters across different implementations. The behaviour and resulting is usually determined by the implementation of the *first* argument to the API function, e.g. 

```clojure
(mmul [[2.0,-1.0,0.0],[-1.0,0.0,3.0]] v)  ;; First argument is a Clojure persistent vector
;; => [0.0 8.0]                           ;; Result is a Clojure persistent vector!
```
(mmul m [1 2 3])                          ;; First argument is a :vectorz vector
;; => #vectorz/vector [5.0,8.0]           ;; Result is a :vectorz vector!

For information on other implementations that may be available see [[Matrix Implementations]].
