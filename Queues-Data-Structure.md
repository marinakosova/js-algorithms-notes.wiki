# What is a Queue?
* A FIFO data structure: first in first out!
* Queues are foundational for more complex data structures
* Insertion and Removal can be done in *O(1)*

![Queue data structure](https://github.com/marinakosova/js-algorithms-notes/blob/master/images/queue.png)

Watch this: [Queue data structure](https://www.youtube.com/watch?v=wjI1WNcIntg)

# How do we use them in programming?
* Background task
* Uploading resources
* Printing / Task processing

# Building a Queue with an array
Use built in array methods like *shift()* and *unshift()*

# Building a Queue with Linked List

``` javaScript
class Node {
    constructor(value) {
        this.value = value;
        this.next = null;
    }
}

class Queue {
    constructor() {
        this.first = null;
        this.last = null;
        this.size = 0;
    }

    enqueue(val) { // add to the end
        let newNode = new Node(val);

        if (!this.first) {
            this.first = newNode;
            this.last = newNode;
        } else {
            this.last.next = newNode;
            this.last = newNode;
        }
        return ++this.size;
    }

    dequeue() {
        if (!this.first) return null;

        let temp = this.first;

        if (this.first === this.last) {
            this.last = null;
        }
        this.first = this.first.next;
        this.size--;

        return temp.value;
    }
}
```

# Big O of Queues
### Insertion - O(1)
### Removal - O(1)
### Searching - O(N)
### Access - O(N)

