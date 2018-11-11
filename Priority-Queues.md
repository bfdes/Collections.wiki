Max-oriented priority queues have a similar API to ordinary queues.

They support two key operations:

- `Push` - pushes an item onto the priority queue,
- `Pop` -  removes and returns the _largest_ item in the priority queue.

A single implementation, the `BinaryHeap`, is available.

Both `Push` and `Pop` take linearithmic time, and the memory the heap occupies is proportional to the number of items it holds.