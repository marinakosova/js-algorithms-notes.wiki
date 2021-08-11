# What is a Binary Heap?

* Very similar to a binary search tree, but with some different rules!
* In a MaxBinaryHeap, parent nodes are always larger than child nodes. In a MinBinaryHeap, parent nodes are always smaller than child nodes
* Binary Heaps are used to implement Priority Queues, which are very commonly used data structures
* They are also used quite a bit, with graph traversal algorithms

# Big O of Binary Heap
* Insertion - O(log N)
* Removal - O(log N)
* Search - O(N)

# Max Binary Heap
* Each parent has at most two child nodes
* The value of each parent node is always greater than its child nodes
* In a max Binary Heap the parent is greater than the children, but there are no guarantees between sibling nodes
* A Binary Heap is as compact as possible. All the children of each node are as full as they can be and left children are filled out first

![Max Binary Heap](https://github.com/marinakosova/js-algorithms-notes/blob/master/images/max-binary-heap2.png)

# Min Binary Heap

![Min Binary Heap](https://github.com/marinakosova/js-algorithms-notes/blob/master/images/min-binary-heap.png)