# [Max Min Difference](https://edabit.com/challenge/LBeNrzWBXkYp4kwYj)
Published by [Someone1](https://edabit.com/user/bi7cvQ3sziZHxhXJa)

arrays math numbers

Given an array of integers, return the difference between the largest and smallest integers in the array.

```
Diff([10, 15, 20, 2, 10, 6]) ➞ 18
// 20 - 2 = 18
```

```
Diff([-3, 4, -9, -1, -2, 15]) ➞ 24
// 15 - (-9) = 24
```

`Diff([4, 17, 12, 2, 10, 2]) ➞ 15`

### Time Complexity:
Both `arr.Max()` and `arr.Min()` functions iterate through the array to find the maximum and minimum values, each taking _O(n)_ time, where 
𝑛 is the number of elements in arr. Thus, the overall complexity is  _O(2n)_. Operations are independent, but method requires **two full passes** through the array. Manual approach can do it in a single pass, avoid the abstraction and overhead of LINQ and take the advantage of low-level optimizations that are harder to achieve with higher-level LINQ methods. This results in twice as fast implementation!

### Space Complexity:
This function only requires a constant amount of space for storing the result of `arr.Max()` and `arr.Min()`, so the space complexity is _O(1)_. The function does not create additional data structures that grow with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:p0UMLSJ4)
Manual approach:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:yDfPQvut)