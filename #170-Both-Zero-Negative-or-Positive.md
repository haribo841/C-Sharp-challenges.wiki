# 170 Both Zero, Negative or Positive

Write a function that returns true if both numbers are: Smaller than 0, OR ... Greater than 0, OR ... Exactly 0 Otherwise, return false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/170%20Both%20Zero%2C%20Negative%20or%20Positive.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/170%20Test.cs) | [Catalog](Home)

## Approach

Accept two negative values, two positive values, or two zero values. Values on opposite sides of zero do not match.

## Current implementation

The excerpt below is from `Program170`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program170
{
    public static bool Both(int n1, int n2) => n1 < 0 && n2 < 0 || n1 == 0 && n2 == 0 || n1 > 0 && n2 > 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests170"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(6, 2, true)]
[TestCase(-6, -9, true)]
[TestCase(6, -2, false)]
[TestCase(0, 0, true)]
[TestCase(100, 1, true)]
[TestCase(-0, 0, true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#057 Both Zero, Negative or Positive.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Both Zero, Negative or Positive](https://edabit.com/challenge/hEWikweXsxQSAgLPX)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

conditions math numbers validation

Write a function that returns `true` if both numbers are:
* Smaller than `0`, OR ...
* Greater than `0`, OR ...
* Exactly `0`

Otherwise, return `false`.

`Both(6, 2) ➞ true`

`Both(0, 0) ➞ true`

`Both(-1, 2) ➞ false`

`Both(0, 2) ➞ false`

Inputs will always be two numbers.

### Time Complexity:
The time complexity is _O(1)_. The function only performs a constant number of operations (three comparisons and two logical `OR` operations), regardless of the values of `n1` and `n2`.

### Space Complexity:
The space complexity is _O(1)_. The function only uses a constant amount of space for storing the input values `n1` and `n2` and does not require additional memory that grows with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:BEMKkgA6)

//Write a function that returns true if both numbers are:
//Smaller than 0, OR ...
//Greater than 0, OR ...
//Exactly 0
//Otherwise, return false.

</details>
