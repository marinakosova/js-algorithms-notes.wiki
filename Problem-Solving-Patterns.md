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

Example #1:
``` javascript
// find the first pair where the sum is 0 (for sorted arrays)
function sumZero(arr) {
    let left = 0
    let right = arr.length - 1

    while(left < right) {
        let sum = arr[left] + arr[right]

        if(sum === 0) {
            return [arr[left], arr[right]]
        } else if(sum > 0) {
            right--
        } else {
            left++
        }
    }
} // O(n)
```

Example #2:
``` javascript
// count the unique values in the array (in sorted arrays)
function countUniqueValues(arr) {
    let i = 0

    for(let j = 1; j < arr.length; j++) {
        
        if(arr[i] !== arr[j]) {
            i++
            arr[i] = arr[j]
        }
    }
    return i + 1
} // O(n)
```
* Sliding Window: involves creating a window which can either be an array or number from one position to another.
Depending on a certain condition, the window either increases or closes (and a new window is created).
Very useful for keeping track of a subset of data in an array/string etc.

Example #1:
``` javascript
// should calculate the maximum sum of n consecutive elements in the array
function maxSubarraySum(arr, num) {
    let maxSum = 0;
    let tempSum = 0;

    if(arr.length < num) return null;

    for(let i = 0; i < num; i++) {
        maxSum += arr[i];
    }
   tempSum = maxSum;

   for(let i = num; i < arr.length; i++) {
    tempSum = tempSum - arr[i - num] + arr[i];
    maxSum = Math.max(maxSum, tempSum);
   }
return maxSum;
} // O(n)
```

* Divide and Conquer: involves dividing a data set into smaller chunks and then repeating a process with a subset of data(for example, binary search, merge sort).
* Dynamic Programming
* Greedy Algorithms
* Backtracking
* Many more!