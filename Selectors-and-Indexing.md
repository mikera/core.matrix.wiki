## Objective

* Provide the ability to view indexed subsets of arrays (like MatLab)
* Convenient syntax
* Consistency with other core.matrix operations / functional style 

## Context

### Performance considerations

General purpose indexing operations add some overhead are provided mainly for developer convenience. They should generally be implemented using fast lower-level core.matrix protocols, so that users of low level operations do not pay the cost of indexing features they are not using.

Some implementations, including Vectorz, provide a facility for lightweight views over subsets of arrays. These are very cheap to construct, and allow mutation of the original array via the view. Ideally, any new APIs would make use of this feature if possible.

## Proposals

### `sel` operator

See PR: https://github.com/mikera/core.matrix/pull/118

### Indexing types

Several types may be useful for indexing along a given dimension:

 - integer values `=>` slice to a specific value on the dimension (removes the dimension)
 - lists / vectors `=>` select the specific indexed values in the order given
 - sets `=>` select the specified elements in numerical order
 - functions `=>` call with (f array dim-number) to get a new indexing value
 - `:all` `=>` selects the entire dimension (all indexes)
 - maps `=>` optional advanced indexing arguments?
 - arbitrary core.matrix vector `=>` use the values in the vector for indexing (treat as a list)

### Indexing functions

### Ordering

### Other??