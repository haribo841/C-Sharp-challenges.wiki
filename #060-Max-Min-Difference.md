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
𝑛 is the number of elements in arr. Thus, the overall complexity is  _O(2n)_. Operations are independent, but method requires **two full passes** through the array. Manual approach can do it in a single pass, avoid the abstraction and overhead of LINQ and take the advantage of low-level optimizations that are harder to achieve with higher-level LINQ methods. This results in twice as fast implementation! Additionally the pairwise technique reduces the number of comparisons from about _2·n_ to about _1.5·n_ in the common case, so fewer branches and fewer executed comparisons.

### Space Complexity:
This function only requires a constant amount of space for storing the result of `arr.Max()` and `arr.Min()`, so the space complexity is _O(1)_. The function does not create additional data structures that grow with the input size.

Diff (simple scan)

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPDdW3DUrsSHilEXxl2GeN_WJ1x-IrbsnNP0RFt5qJ0oSucDDlB_y44moSj9IouIJtRt_BHPcqtyS60Hu-WSEUk8tpIAfFfia1kRnyn6Soi7Zz3o3GBgI7N--Equv8gDX-OhaUTUgQYfQXML5mHy5_J=w305-h911-s-no-gm?authuser=0)

DiffOptimized (pairwise)

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMPCLLGKWHt5vKSfMzgN55TVF7pL_WT8PQEoTzDOcQ4cq0Wkg0GsfY8VhMSyrYmG0L7iOJcb6prB4jUv6i1CCRD7IynYfTNZHn0j9I5e-Ps-eF0sce7mLe8X7K2ppLjTeMjorQ8fT58xYKSMtWV6KN_=w541-h911-s-no-gm?authuser=0)

DiffOptimizedCompact (pairwise, compact)

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOGcGflB7UeO65p5ML0R4o62nnT_aQWgbGnMy-dzAx4b-ejR66UPsIO_r5si3CQbDqBnpRQQaC_kX38k0q0oxO51j9w9ZH-gVFoLclk6rqDFmApz4-0iT_U0DgIX07jEnk8tmCOheFH3_EfFYCL3lBh=w474-h911-s-no-gm?authuser=0)