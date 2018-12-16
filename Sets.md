The `ISet` interface defines a mathematical set abstraction.
Supported operations:
* `Contains` - Find out whether a given key is in the set
* `Add` or `Remove` keys from the set

Two implementations are available:

| Implementation    | Performance                        | Std. lib equivalent |
| ----------------- | ---------------------------------- | ------------------- |
| `HashSet`         | Constant (amortized)               | `HashSet`           |
| `TreeSet`         | Logarithmic                        | None                |

The underlying implementations are modified `HashMap` and `RedBlackTree` structures respectively, so performance and memory usage of typical operations are comparable to their symbol table counterparts.

Note that the `TreeSet`, like the `RedBlackTree`, only accepts keys that have a total ordering.

In future `Union` and `Intersection` operations will be available.
