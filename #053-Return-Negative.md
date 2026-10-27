# 053 Return Negative

Create a function that takes a number as an argument and returns negative of that number. Return negative numbers without any change.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/053%20Return%20Negative.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/053%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program53`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program53
{
    public static int ReturnNegative(int n) => n < 0 ? n : -n;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests53"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(-4, -4)]
[TestCase(212, -212)]
[TestCase(-125, -125)]
[TestCase(932123, -932123)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#047 Return Negative.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Return Negative](https://edabit.com/challenge/tYMRxtwDZAeyGnqaL)
Published by [Einy](https://edabit.com/user/5f6oSeq4r5WTXLdCQ)

language_fundamentals logic numbers

Create a function that takes a number as an argument and returns negative of that number. Return negative numbers without any change.

`returnNegative(4) ➞ -4`

`returnNegative(15) ➞ -15`

`returnNegative(-4) ➞ -4`

`returnNegative(0) ➞ 0`

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a single comparison (`n > 0`) and either returns `-n` or `n` based on the result.

### Space Complexity:
The time complexity of this function is _O(1)_. The function only uses a constant amount of space for the parameter n and the return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPXrX_zzS4glbMxX66_cO4WcMyxSvAEpE_uSUYVhVfnXq3yURHECXdQemvqa28FCeLerM8kzdOT6hmCRiBE3wPbV32FxIDXxjTRwrJzS313ki1g2EhIbNQSMotzbQAR22SZtM3l8IR8H4IHaMPPqFms=w537-h911-s-no-gm?authuser=0)

</details>
