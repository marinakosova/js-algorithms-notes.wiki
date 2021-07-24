# Big O Notation
## Counting operations
The number of operations grows roughly proportionally with n
``` javascript
 function addUpTo(n) {
        return n * (n + 1) / 2; // 3 simple operations (*, +, /)
    }
```
Big O allows you to talk formally about how the runtime of an algorithm grows as the inputs grow.
