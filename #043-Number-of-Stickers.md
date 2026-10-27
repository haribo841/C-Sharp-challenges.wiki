# 043 Number of Stickers

Given a Rubik's Cube with a side length of n, return the number of individual stickers that are needed to cover the whole cube.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/043%20Number%20of%20Stickers.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/043%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program43`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program43
{
    public static int HowManyStickers(int n) => 6 * n * n;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests43"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 6)]
[TestCase(2, 24)]
[TestCase(3, 54)]
[TestCase(4, 96)]
[TestCase(5, 150)]
[TestCase(6, 216)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#036 Number of Stickers.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Number of Stickers](https://edabit.com/challenge/GNf326hy7EDkTmRRu)
Published by [Werdna](https://edabit.com/user/buX4mCQhtXCfBjeno)

algebra math

Given a Rubik's Cube with a side length of `n`, return the number of individual stickers that are needed to cover the whole cube.

* The Rubik's cube of side length `1` has **6 stickers**.
* The Rubik's cube of side length `2` has **24 stickers**.
* The Rubik's cube of side length `3` has **54 stickers**.

`HowManyStickers(1) ➞ 6`

`HowManyStickers(2) ➞ 24`

`HowManyStickers(3) ➞ 54`

Keep in mind there are 6 faces to keep track of.

Expect only positive whole numbers.

### Time Complexity:
The time complexity of `howManyStickers` is _O(1)_, or constant time. The function performs a fixed number of arithmetic operations (multiplication and addition) that do not depend on the input size.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter 𝑛 and the return value (an integer).

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOvMA4FeiSpK3UqnAS1XeWUvfLRBVP8QzZx5pr5R1l9-vIo02KNk6yqLeDx-djvyYhVhSs5rAJvcoKUJYt_HL4eUcejY_3aWesDIyQftuGCe7dpOhP87EdbGOGLgeH9z75mhvdyyg_pQk5DyS4qldsR=w458-h911-s-no-gm?authuser=0)

</details>
