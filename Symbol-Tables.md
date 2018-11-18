The `IMap` interface defines a symbol table abstraction.

A symbol table maps each `Key` from a set to a `Value`.

* `Get`, `Put`, `Delete` - Fetch, place and delete key-value pairs from the table respectively
* `Contains` - Determines whether a key exists in the table
* `Pairs` - iterate through the key-value pairs of the table

Two implementations are available:

| Implementation    | Performance                        | Std. lib equivalent |
| ----------------- | ---------------------------------- | ------------------- |
| `HashMap`         | Constant (amortized)               | `Dictionary`        |
| `TreeMap`         | Logarithmic                        | `SortedDictionary`  |

`HashMap` indexes keys into an array by their hash value, in that sense it forms an associative array abstraction.

Hash collisions are dealt with by **separate chaining**. The backing array is resized to maintain rapid access to pairs.

`TreeMap` wraps over a `RedBlackTree` and limits the API to that of `IMap`.

Unlike `HashMap` the performance profile is consistent, but keys must be totally ordered.






 
