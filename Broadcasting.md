`core.matrix` supports *Broadcasting*, which is a way of extending arrays to a higher dimensionality shape as needed in various operations.

There are two types of broadcasting:

 - **Explicit broadcasting**: You can tell core.matrix to broadcast any array to a higher dimensionality shape, and get back an array of the shape requested 
 - **Implicit broadcasting**: Some core.matrix functions support automatic broadcasting, so that a lower-dimensional argument will be automatically broadcasted to match the shape of the other argument(s)

### Explicit Broadcasting

The `clojure.core.matrix/broadcast` function can be used to explicitly broadcast an array (or scalar to a specific shape.

``` clojure
;; broadcasting a length 2 vector to a 3x2 matrix:
(broadcast [1 2] [3 2])
; => #<NDWrapper [[1 2] [1 2] [1 2]]>

;; Broadcasting a scalar value to a 3x2 matrix
(broadcast 1.0 [3 2])
; => #<NDWrapper [[1.0 1.0] [1.0 1.0] [1.0 1.0]]>
```