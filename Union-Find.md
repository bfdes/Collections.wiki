The `IUnionFind` structures can be used to 
- connect nodes (encoded as integers) with `Union`, or 
- query whether they belong to the same connected component with `Connected`.

They are commonly used to build algorithms to solve dynamic connectivity problems.

Two implementations are provided:

| Implementation \ Operation | Connected   | Union       |
| -------------------------- | ----------- | ------------|
| `QuickFind`                | Constant    | Linear      |
| `QuickUnion`               | Logarithmic | Logarithmic |

`QuickFind` should only be used when the number of reads will far outweigh the number of writes.

Both implementations occupy as much space as there are nodes (n.b. the problem size must be specified ahead of time).