# Javascript has a sort method...
Tell Javascript how to sort:

``` javascript
// comparator function
function numberCompare(num1, num2) {
    return num1 - num2;
}

[6, 4, 15, 10].sort(numberCompare); // [4, 6, 10, 15]
```

# BubbleSort
### A sorting algorithm where the largest values bubble up to the top!

``` javascript
// Swap function
function swap(arr, idx1, idx2) {
    let temp = arr[idx1];
    
    arr[idx1] = arr[idx2];
    arr[idx2] = temp;
}

function bubbleSort(arr) {
    let noSwap;

    for (let i = arr.length; i > 0; i--) {
        noSwap = true;

        for (let j = 0; j < i - 1; j++) {

            if (arr[j] > arr[j + 1]) {
                let temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                noSwap = false;
            }
        }
        if (noSwap) break;
    }

    return arr;
} // O(n2)
```