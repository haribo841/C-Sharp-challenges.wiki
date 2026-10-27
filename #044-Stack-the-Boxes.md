# 044 Stack the Boxes

Some of the cubes are hidden behind other cubes. Model one consists of one cube. Model two consists of four cubes, and so on... Write a function that takes a number n and returns the number of stacked boxes in a model n levels high, visible and invisible.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/044%20Stack%20the%20Boxes.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/044%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program44`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program44
{
    public static int StackBoxes(int n) => n * n;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests44"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 1)]
[TestCase(2, 4)]
[TestCase(0, 0)]
[TestCase(5, 25)]
[TestCase(27, 729)]
[TestCase(196, 38416)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#037 Stack the Boxes.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Stack the Boxes](https://edabit.com/challenge/h2BGWkeBcoiW2tSXX)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algebra algorithms logic math numbers

Some of the cubes are hidden behind other cubes. Model one consists of one cube. Model two consists of four cubes, and so on...
Write a function that takes a number `n` and returns the number of stacked boxes in a model `n` levels high, visible and invisible.

`StackBoxes(1) ➞ 1`

`StackBoxes(2) ➞ 4`

`StackBoxes(0) ➞ 0`

Step `n` is a positive integer.

### Time Complexity:
The time complexity of the `StackBoxes` function is  _O(1)_.
The function performs a single multiplication operation, regardless of the input size.

### Space Complexity:
The space complexity is also _O(1)_. The function only needs storage for the input parameter 𝑛 and the return value (an integer).

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczN6iiQqVjH1cLAGXkNj80IqNmoGGY9evHBOyBjDZ9IdwioGMJwERcFqx5yHYdio_d8BIj679FQKVp1sRVgUAlygQRYIwjOpE77kaiOjKqeotJcr3bI5CSq659YScWeCxHLudqwPXqsKlDDFkGJ0gtes=w394-h911-s-no-gm?authuser=0)

</details>
