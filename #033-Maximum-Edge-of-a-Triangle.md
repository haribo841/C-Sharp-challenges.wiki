# 033 Maximum Edge of a Triangle

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/033%20Maximum%20Edge%20of%20a%20Triangle.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/033%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program33`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program33
{
    public static int NextEdge(int side1, int side2) => side1 + side2 - 1;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests33"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(5, 4, 8)]
[TestCase(8, 3, 10)]
[TestCase(7, 9, 15)]
[TestCase(10, 4, 13)]
[TestCase(7, 2, 8)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#026 Maximum Edge of a Triangle.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Maximum Edge of a Triangle](https://edabit.com/challenge/BFv477kwQm7HDHb6p)
Published by [Robert Halliday](https://edabit.com/user/jAF3wf755tumsRz3P)

algorithms math numbers

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

`NextEdge(8, 10) ➞ 17`

`NextEdge(5, 7) ➞ 11`

`NextEdge(9, 2) ➞ 10`

`(side1 + side2) - 1` = maximum range of third edge.

The side lengths of the triangle are positive integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `nextEdge` is _O(1)_, or constant time. The function performs a fixed number of operations (one addition and one subtraction(or decremenation)), regardless of the values of `side1` and `side2`. Thus, the function completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters (`side1` and `side2`) and the return value (an integer). There is no additional memory allocation that varies with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNY30hxA65r3ia2J40KltoWSGaSsprwwPx_GnVfPN52f7SnMGGlDHrGgOcDqEA6as8ysG9KnuXrYyFmYmWSDF0knB3UJvrdLs1cq8SaCX-maClM8DOnTYTihH3cVBGcnp-pdrcHZSlYLBYWOHBEJEsy=w417-h911-s-no-gm?authuser=0)

</details>
