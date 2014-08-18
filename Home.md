Welcome to the core.matrix wiki!

### About

`core.matrix` is an API and library for multi-dimensional matrix and vector maths in Clojure.

Key objectives:

* Provide a clear, standard API / abstraction for matrix and vector maths in Clojure
* Enable pluggable support for different underlying matrix library implementations
* Provide a general purpose n-dimensional array implementation (NumPy style)
* Provide a foundation layer for other projects (e.g. [Incanter](http://incanter.org/))
* Maintain excellent performance wherever possible

### Tutorials / guides

* [[Vectors vs. Matrices]] - FAQ on the differences between 1D vectors and 2D matrices
* [[Broadcasting]] - how broadcasting works in `core.matrix`
* [[Views]] - what are views, and how to use them
* [[Matrix Implementations]] - what `core.matrix` implementations are currently available?
* [vectorz-clj examples](https://github.com/mikera/vectorz-clj/wiki/Examples) - external link to vectorz-clj 
* [[Singular Value Decomposition]] - Singular Value Decomposition
* [[LU Decomposition]] - LU Decomposition
* [[QR Decomposition]] - QR Decomposition
* [[Cholesky Decomposition]] - Cholesky Decomposition
* [[Eigen Decomposition]] - Eigen Decomposition

### Information for core.matrix developers and implementers

Dmitry (si14) has contributed some nice visualizations of core.matrix protocol implementation coverage and performance:

 - [Implementation coverage](http://mikera.github.io/core.matrix/summary.html)
 - [Performance matrix](http://mikera.github.io/core.matrix/bench.html)

Wiki Links:
* [[core.matrix internals]]
* [[Implementation Guide]] - for people building a core.matrix implementation
* [[Contributing]]

### Work in progress/ design discussion

These pages contain working ideas, notes and discussions for future development.

* [[Core design ideas]]
* [[Selectors and Indexing]]
* [[Sorting]]
* [[NDArray Implementation]] - design notes for Clojure NDArray implementation
* [[Linear algebra API proposal]]
* [[Dataset API proposal]]