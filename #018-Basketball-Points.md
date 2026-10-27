# 018 Basketball Points

You are counting points for a basketball game, given the amount of 3-pointers scored and 2-pointers scored, find the final points for the team and return that value ([2 -pointers scored, 3-pointers scored]).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/018%20Basketball%20Points.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/018%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program18`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program18
{
    public static int Points(int twoPointers, int threePointers) => twoPointers * 2 + threePointers * 3;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests18"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 1, 5, TestName = "{0}*2+{1}*3 is equal to {2}")]
[TestCase(1, 2, 8, TestName = "{0}*2+{1}*3 is equal to {2}")]
[TestCase(2, 1, 7, TestName = "{0}*2+{1}*3 is equal to {2}")]
[TestCase(2, 2, 10, TestName = "{0}*2+{1}*3 is equal to {2}")]
[TestCase(69, 420, 1398, TestName = "{0}*2+{1}*3 is equal to {2}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Basketball Points](https://edabit.com/challenge/mKLy6ZN4ZhHdWTeQm)
Published by [Einy](https://edabit.com/user/5f6oSeq4r5WTXLdCQ)

language_fundamentals math numbers

You are counting points for a basketball game, given the amount of 3-pointers scored and 2-pointers scored, find the final points for the team and return that value (2 -pointers scored, 3-pointers scored).

`points(1, 1) ➞ 5`

`points(7, 5) ➞ 29`

`points(38, 8) ➞ 100`

### Time Complexity:
The time complexity of `points` is _O(1)_, or constant time. Calculating the total points involves two multiplications and one addition, which are basic arithmetic operations independent of the input values. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters `twoPointers` and `threePointers` and the return value (an integer). No additional space is required that varies with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOPe61SvmDqg_-o7snzL_-v6ORqmsa19hBiFpCHX1NagZ-pYXPy5epQ4XlFKQmnIfWb-wnS0rP089x571BM8Uixci2RXhRTCCxCeW4PHz71e1qM1QhLMAM_FWspFSXY_b5yhakSYI-0BMNMofMIxJlI=w1560-h782-s-no-gm?authuser=4)

</details>
