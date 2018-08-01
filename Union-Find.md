The `UnionFind` structures can be used to 
- connect nodes (encoded as integers) with `Union`, or 
- query whether they belong to the same connected component with `Connected`.

Commonly used to build algorithms to solve dynamic connectivity problems. Two implementations available:

- `QuickFind` - takes constant time to perform the `Connected` operation, but linear time to perform `Union`
- `QuickUnion` - takes logarithmic time to perform `Connected` and `Union` operations

`QuickFind` should only be used when the number of reads will far outweigh the number of writes.