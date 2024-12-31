# [Return the Last Element in an Array](https://edabit.com/challenge/oMFuP2d4Qr53HG588)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

arrays language_fundamentals validation

Create a function that accepts an array and returns the last item in the array. The array can contain **any** of C#'s primitive data types.

`GetLastItem([1, 2, 3]) ➞ 3`

`GetLastItem(["cat", "dog", "duck"]) ➞ "duck"`

`GetLastItem([true, false, true]) ➞ true`

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. Accessing the last item in an array using an index (e.g., `arr[^1]` or `arr[arr.Length - 1])` is a constant time operation.

### Space Complexity:
The space complexity is _O(1)_. The function does not allocate any additional space apart from storing the reference to the last element, which does not depend on the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ewizaW3x)