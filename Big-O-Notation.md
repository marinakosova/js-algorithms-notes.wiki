![Big O chart](https://github.com/marinakosova/js-algorithms-notes/blob/master/images/big-o-chart.jpeg)
## Counting operations
``` javascript
function addUpTo(n) {
        let total = 0; // only 1 assignment
        for (let i = 1; i <= n; i++) { // i++ - as n grows more additiona and assignments
            total += i; // as n grows more additiona and assignments
        }
        return total;
    }
    // n operations
```
Big O allows you to talk formally about how the runtime of an algorithm grows as the inputs grow.
The number of operations grows roughly proportionally with n
``` javascript
 function addUpTo(n) {
        return n * (n + 1) / 2; // 3 simple operations (*, +, /)
    }
```
## Big O Shorthands
1. Arithmetic operations are constant
2. Variable assignment is constant
3. Accessing elements in an array (by index) or object (by key) os constant
4. In a loop, the complexity is the length of the loop times the complexity of whatever happens inside of the loop
``` javascript
function printAllPairs(n) {
        for (let i = 0; i < n; i++) {
            for (let j = 0; j < n; j++) { // nested loop
                console.log(i, j)
            }
        }
    }
// O(n) operation inside of an O(n) operations O(n * n) = O(n2)
```