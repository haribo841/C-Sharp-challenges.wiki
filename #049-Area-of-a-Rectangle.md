# 049 Area of a Rectangle

Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return -1.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/049%20Area%20of%20a%20Rectangle.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/049%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program49`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program49
{
    public static int Area(int h, int w) => h <= 0 || w <= 0 ? -1 : h * w;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests49"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(5, 3, 15)]
[TestCase(8, 5, 40)]
[TestCase(5, 4, 20)]
[TestCase(2, 3, 6)]
[TestCase(10000, 10000, 100000000)]
[TestCase(-2, -5, -1)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#043 Area of a Rectangle.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Area of a Rectangle](https://edabit.com/challenge/Brjw6ZuGjmgE5sEsh)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

algebra geometry math

Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return `-1`.

`area(3, 4) ➞ 12`

`area(10, 11) ➞ 110`

`area(-1, 5) ➞ -1`

`area(0, 2) ➞ -1`

### Time Complexity:
The time complexity of this function is _O(1)_. This function performs a constant amount of work:
It checks two conditions (`h <= 0` and `w <= 0`), which are _O(1)_.
It performs a multiplication (`h * w`) if the conditions are not met, which is also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function only uses a constant amount of space for storing the parameters and result. No additional space is required that grows with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPib8e-CSMUc3qu6Ohw1FBCLH6km6j-WIkxEaDdJwU2L3RofQZVZ5WwaSRRafc31BimjV1fHr3DLqzifuGhyvPs83T8_SB-WycoFCQKgWpr8hJxCkySvBNV8_hZzdklOrYSmA4X3qQ3Z2CMxi8lyPXi=w448-h911-s-no-gm?authuser=0)

</details>
