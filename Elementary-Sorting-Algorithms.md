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

# Selection Sort
### Similar to bubble sort, but instead of first placing large values into sorted position, it places small values into sorted position.

``` javascript
function selectionSort(arr) {

    for (let i = 0; i < arr.length; i++) {
        let minValue = i;

        for (let j = i + 1; j < arr.length; j++) {

            if (arr[j] < arr[minValue]) {
                minValue = j;
            }
        }
        if (i !== minValue) {

            let temp = arr[i];
            arr[i] = arr[minValue];
            arr[minValue] = temp;
        }
    }
    return arr;
} // O(n2)
```

# Insertion Sort
### Builds up the sort by gradually creating a larger left half which is always sorted.

``` javascript
function insertionSort(arr) {
        for (let i = 1; i < arr.length; i++) {
            let currentVal = arr[i];
            let j;

            for (j = i - 1; j >= 0 && arr[j] > currentVal; j--) {
                arr[j + 1] = arr[j];
            }
            arr[j + 1] = currentVal;
        }
        return arr;
    } // O(n2)
```