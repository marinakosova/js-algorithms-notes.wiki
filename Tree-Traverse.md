# Traversing a Tree - Two ways:
* Breadth-first Search
* Depth-first Search

Watch this: [BFS and DFS in a Binary Tree](https://www.youtube.com/watch?v=uWL6FJhq5fM)

# Breadth-first Search

![Breadth-first search](https://github.com/marinakosova/js-algorithms-notes/blob/master/images/BFS.png)

``` javascript
// Breadth-first Search using Binary Search Trees
    BFS() {
        let node = this.root;
        let data = [];
        let queue = [];

        queue.push(node);

        while (queue.length) {
            node = queue.shift();
            data.push(node.value);

            if (node.left) queue.push(node.left);
            if (node.right) queue.push(node.right);
        }
        return data;
    }
```