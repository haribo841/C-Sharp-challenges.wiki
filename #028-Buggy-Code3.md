# 028 Buggy Code3

Fix the code in the code tab to pass this challenge (only syntax errors).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/028%20Buggy%20Code3.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/028%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program28`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program28
{
    public static string Sumarray(int[] arr)
    {
        int sum = 0;
        for (int i = 0; i < arr.Length; i++)
        {
            sum += arr[i];

        }
        return sum.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests28"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4, 5 }, "15")]
[TestCase(new int[] { -1, 0, 1 }, "0")]
[TestCase(new int[] { 0, 4, 8, 12 }, "24")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code (Part 3)](https://edabit.com/challenge/rvyBxDpuZEgFef8dA)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs language_fundamentals noC#equivalent

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`sumArray([1, 2, 3, 4, 5]) ➞ 15`

`sumArray([-1, 0, 1]) ➞ 0`

`sumArray([0, 4, 8, 12]) ➞ 24`

READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity is _O(n)_, where _n_ is `arr.Length`.
The `for` loop iterates once over the entire array and performs a constant-time addition on each element.

### Space Complexity:
The space complexity is also _O(1)_. The method uses a fixed number of local variables (`sum`, `i`) regardless of input size. The returned string is a constant-size representation of the final integer relative to the input size, so it does not change the auxiliary space complexity.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOyEvexiAXDDhCmCpIdi9Nwh_wEhijA4k6nZsrAY6_rTi_ESu3eOVwpjRG0USvuQMnD-u3KkfMDys0TJorFOj5U9xpU8VPX_Fzd5nHLPayIa6tS7hKn6t0dSPtQGzJNY2RJbAZrcvK6f-ZlKztndq3K=w419-h911-s-no-gm?authuser=0)

</details>
