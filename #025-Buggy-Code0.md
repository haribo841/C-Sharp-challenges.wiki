# 025 Buggy Code0

Create a function that takes the number of wins, draws and losses and calculates the number of points a football team has obtained so far.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/025%20Buggy%20Code0.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/025%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program25`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program25
{
    public static string Has_bugs(bool buggy_code)
    {
#pragma warning disable IDE0046 // Convert to conditional expression
        if (buggy_code)
        {
            return "sad days";

        }
        else
        {
            return "it's a good day";

        }
#pragma warning restore IDE0046 // Convert to conditional expression
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests25"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(true, "sad days")]
[TestCase(false, "it's a good day")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#025 Buggy Code0.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code](https://edabit.com/challenge/9p6Lfwu8tYazvaHGe)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs language_fundamentals noC#equivalent

The challenge is to try and fix this buggy code, given the inputs `true` and `false`. See the examples below for the expected output.

`has_bugs(true) ➞ "sad days"`

`has_bugs(false) ➞ "it's a good day"`

Don't overthink this challenge (look at the syntax and correct it).

### Time Complexity:
The space complexity is _O(1)_. The function does a single boolean check and returns one of two constant results. No loops or recursion, so best/worst/average are constant.

### Space Complexity:
The space complexity is also _O(1)_. No allocations or data structures proportional to input size. (The returned strings are compile-time interned literals, so they don’t incur per-call heap allocation; even if they did, their size is constant.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMPuQ4q6TV-0bojhn3JYGudPJNylaolanwvlRd_UTjmRWtJvnOP8ORSkKHtLMTMKbGgB0H6MItO-l34uE9Z1TK1Z3yPUhnukom-kMnzUa9_WHPYLSXty1StIi9cA6DbP3Vjawgh4Jlj8AcnJQWD-DJS=w754-h911-s-no-gm?authuser=0)

</details>
