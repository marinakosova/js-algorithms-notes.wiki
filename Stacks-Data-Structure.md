# What is a Stack?
* A LIFO data structure: the last element added to the stack will be the first element removed from the stack
* They are not a built in data structure in JavaScript, but are relatively simple to implement

![Stack data structure](https://github.com/marinakosova/js-algorithms-notes/blob/master/images/stack.png)

Watch this: [ the basic concepts and functions of a stack data structure](https://www.youtube.com/watch?v=FNZ5o9S9prU)

# Where Stacks are used?
* Managing function invocations (recursion)
* Undo / Redo
* Routing (the history object) is treated like a stack!

# Array implementation
Use built in array methods like *push()* and *pop()*.

# Linked List implementation

``` javascript
class Node {
    constructor(value) {
        this.value = value;
        this.next = null;
    }
}

class Stack {
    constructor() {
        this.first = null;
        this.last = null;
        this.size = 0;
    }

    push(val) {
        let newNode = new Node(val);

        if (!this.first) {
            this.first = newNode;
            this.last = newNode;
        } else {
            let temp = this.first;

            this.first = newNode;
            this.first.next = temp;
        }
        return ++this.size;
    }

    pop() {
        if (!this.first) return null;

        let temp = this.first;

        if (this.first === this.last) {
            this.last = last;
        }
        this.first = this.first.next;
        this.size--;

        return temp.value;
    }
}

let stack = new Stack();
stack.push(23);
stack.pop(23);
```

# Big O of Stack
### Insertion - O(1)
### Removal - O(1)
### Searching - O(N)
### Access - O(N)