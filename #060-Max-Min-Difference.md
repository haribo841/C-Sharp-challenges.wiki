# 060 Max Min Difference

Find the difference between the largest and smallest values in a nonempty integer array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/060%20Max%20Min%20Difference.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/060%20Test.cs) | [Catalog](Home)

## Approach

Scan the array for its minimum and maximum, then subtract. The file also keeps two pairwise variants. NUnit checks all three implementations on the same examples and on 1,000 arrays from a seeded generator. No new timing results are claimed by this update.

All three variants reject `null` with `ArgumentNullException` and an empty array with `ArgumentException`. A singleton returns zero. Subtraction is checked: a difference outside the `int` range throws `OverflowException`. The same rules apply to exercise 071, which delegates to this implementation.

## Current implementation

The excerpt below is from `Program60`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program60
{
    public static int Diff(int[] arr)
    {
        int min = FirstValue(arr);
        int max = min;

        for (int i = 1; i < arr.Length; i++)
        {
            int num = arr[i];
            if (num > max) max = num;
            if (num < min) min = num;
        }
        return checked(max - min);
    }

    public static int DiffOptimized(int[] arr)
    {
        int min = FirstValue(arr);
        int len = arr.Length;
        int max = min;
        int i = 1;
        // process pairs
        for (; i + 1 < len; i += 2)
        {
            int v1 = arr[i];
            int v2 = arr[i + 1];

            if (v1 < min) min = v1;
            else if (v1 > max) max = v1;

            if (v2 < min) min = v2;
            else if (v2 > max) max = v2;
        }

        // handle leftover
        for (; i < len; i++)
        {
            int v = arr[i];
            if (v < min) min = v;
            else if (v > max) max = v;
        }
        return checked(max - min);
    }

    // New compact optimized implementation (pairwise local min/max)
    public static int DiffOptimizedCompact(int[] arr)
    {
        int min = FirstValue(arr);
        int n = arr.Length;
        int max = min;
        int i = 1;
        for (; i + 1 < n; i += 2)
        {
            int a = arr[i], b = arr[i + 1];
            int localMin = a < b ? a : b;
            int localMax = a < b ? b : a;
            if (localMin < min) min = localMin;
            if (localMax > max) max = localMax;
        }

        if (i < n)
        {
            int v = arr[i];
            if (v < min) min = v;
            else if (v > max) max = v;
        }

        return checked(max - min);
    }

    private static int FirstValue(int[] arr)
    {
        ArgumentNullException.ThrowIfNull(arr);
        if (arr.Length == 0)
        {
            throw new ArgumentException("The array must contain at least one value.", nameof(arr));
        }

        return arr[0];
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests60"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { -9, -8, 6, -9, 15, 6 }, 24)]
[TestCase(new int[] { -5, 6, 18, 4, 16, -2 }, 23)]
[TestCase(new int[] { -2, 20, -9, -9, -2, -7 }, 29)]
[TestCase(new int[] { 4, -2, 11, -9, 15, 2 }, 24)]
[TestCase(new int[] { 15, 10, 3, -6, 6, 19 }, 25)]
[TestCase(new int[] { 1, 7, 18, -1, -2, 9 }, 20)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#054 Max Min Difference.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Max Min Difference](https://edabit.com/challenge/LBeNrzWBXkYp4kwYj)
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

</details>
