# Some Patterns...
* Frequency Counter: 
The Frequency Counter pattern uses an object or set to collect values and the frequency of those values.
This pattern is often used with an array or a string, and allows you to avoid nested loops (quadratic time complexity O(n²)).

Example #1:
``` javascript
function same(arr1, arr2) {
    if (arr1.length !== arr2.length) return false

    let frequencyCounter1 = {}
    let frequencyCounter2 = {}

    for (let val of arr1) {
        frequencyCounter1[val] = (frequencyCounter1[val] || 0) + 1
    }
    for (let val of arr2) {
        frequencyCounter2[val] = (frequencyCounter2[val] || 0) + 1
    }
    for (let key in frequencyCounter1) {
        if (!(key ** 2 in frequencyCounter2)) {
            return false
        }
        if (frequencyCounter2[key ** 2] !== frequencyCounter1[key]) {
            return false
        }
    }
    return true
} // O(n)
```
Example #2:
``` javascript
function validAnagram(first, second) {
    if(first.length !== second.length) return false

    const lookup = {}

for(let i = 0; i < first.length; i++) {
    let letter = first[i]
    if(lookup[letter]) {
        lookup[letter] += 1
    } else {
        lookup[letter] = 1
    }
}
for(i = 0; i < second.length; i++) {
    let letter = second[i]
    if(!lookup[letter]) {
       return false
    } else {
        lookup[letter] -= 1
    }
}
return true
} // O(n)
```
* Multiple Pointers: used to create pointers or values that correspond to an index or position and move towards the beginning, end or middle based on a certain condition.
* Sliding Window
* Divide and Conquer
* Dynamic Programming
* Greedy Algorithms
* Backtracking
* Many more!