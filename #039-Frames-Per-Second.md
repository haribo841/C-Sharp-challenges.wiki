# 039 Frames Per Second

Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/039%20Frames%20Per%20Second.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/039%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program39`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program39
{
    public static int Frames(int minutes, int fps) => fps * minutes * 60;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests39"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 1, 60)]
[TestCase(10, 1, 600)]
[TestCase(10, 25, 15000)]
[TestCase(500, 60, 1800000)]
[TestCase(0, 60, 0)]
[TestCase(99, 1, 5940)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#032 Frames Per Second.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Frames Per Second](https://edabit.com/challenge/jX2Hjsk5Xf6T3qdur)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algorithms language_fundamentals math numbers

Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.

`Frames(1, 1) ➞ 60`

`Frames(10, 1) ➞ 600`

`Frames(10, 25) ➞ 15000`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

### Time Complexity:
The time complexity of `frames` is _O(1)_, or constant time. The function performs a fixed number of multiplications, independent of the input values of `minutes` or `fps`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`minutes` and `fps`) and the return value (an integer). No additional memory is allocated that scales with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPx24f-2jYdYSHAN-L2OHm0zxiNKLUOxTeLWm63r5LdemahL_uiqXRGulh27VKdMLobAdLbLIUbkNVJUhlfJzGK-mG1nnISDGt_utORYkXaZsltkFeUJZsVihDzgDxCX0S5MJgenLd6XxSwOfHrxW3Q=w428-h911-s-no-gm?authuser=0)

</details>
