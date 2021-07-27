# What is Recursion?
### A process (a function in our case) that calls itself.
# How recursive functions work?
### Invoke the same function with a different input until you reach your base case!
# Base Case
### The condition when the recursion ends.

Example #1:
``` javascript
function countDown(num) {
    if(num <= 0) {
        console.log('All done!');
        return; // must have return
    }
    console.log(num);
    num--;
    countDown(num);
}
```

Example #2:
``` javascript
function sumRange(num) {
    if(num === 1) return 1;

    return num + sumRange(num - 1);
}
```

Example #3:
``` javascript
function factorial(num) {
    if(num === 1) return 1;

    return num * factorial(num - 1);
}
```
# Helper Method Recursion
``` javascript
function outer(input) {

    let outerScopedVariable = []

    function helper(helperInput) {
        // modify the outerScopedVariable
        helper(helperInput--);
    }
    helper(input);

    return outerScopedVariable;
}
```

Example:
``` javascript
function collectOddValues(arr) {
    let result = [];

    function helper(helperInput) {

        if(helperInput.length === 0) return;

        if(helperInput[0] % 2 !== 0) {
            result.push(helperInput[0]);
        }

        helper(helperInput.slice(1));
    }

    helper(arr);

    return result;
}
```