This Wiki page provides a quick introduction to get started with core.matrix, and an overview of key features.

### 1. Adding the core.matrix dependency

First task is to ensure that `core.matrix` is available in your project. The simplest way is to include it as a dependency from Clojars using either Leiningen or Maven. The latest dependency information is:

[![Clojars Project](http://clojars.org/net.mikera/core.matrix/latest-version.svg)](http://clojars.org/net.mikera/core.matrix)

### 2. Use or require the `clojure.core.matrix` API namespace

The majority for the `core.matrix` API is provided as functions in the `clojure.core.matrix` namespace. You can either `use` or `require` this namespace. If requiring, the usual convention is to use the alias `m` so that functions can be accesses as `m/add` etc. However for the purposes of this guide we will `use` the namespace at the REPL as follows:

```clojure
(use 'clojure.core.matrix)
```