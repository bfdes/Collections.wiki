The `ISet` interface defines a mathematical set abstraction.
Supported operations:
* `Contains`, `IsEmpty`
* `Add`, `Remove`

Two implementations are available:

| Implementation    | Performance                        | Std. lib equivalent |
| ----------------- | ---------------------------------- | ------------------- |
| `HashSet`         | Constant (amortized)               | `HashSet`           |
| `TreeSet`         | Logarithmic                        | None                |

The underlying implementations are modified `HashMap` and `RedBlackTree` structures, so performance and memory usage of typical operations are comparable.

In future `Union` and `Intersection` operations will be implemented to closely mirror mathematical usage.
