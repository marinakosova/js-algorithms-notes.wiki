# Javascript has Search!
There are many different search methods on arrays in Javascript:
* indexOf
* includes
* find
* findIndex
### But how do these functions work? (linear search)
# Linear Search

``` javascript
function searchLinear(arr, value) {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === value) {
            return i;
        }
    }
    return -1;
} // O(n)
```

# Binary Search
* Binary search is a much faster form of search
* Rather than eliminating one element at a time, you can eliminate half of the remaining elements at a time
* Binary search only works on sorted arrays!