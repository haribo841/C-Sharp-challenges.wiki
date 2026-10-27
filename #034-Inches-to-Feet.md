# 034 Inches to Feet

Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/034%20Inches%20to%20Feet.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/034%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program34`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program34
{
    public static int InchesToFeet(int inches) => inches / 12;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests34"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(12, 1, TestName = "{0} inches are {1} feet")]
[TestCase(360, 30, TestName = "{0} inches are {1} feet")]
[TestCase(3612, 301, TestName = "{0} inches are {1} feet")]
[TestCase(324, 27, TestName = "{0} inches are {1} feet")]
[TestCase(3012, 251, TestName = "{0} inches are {1} feet")]
[TestCase(11, 0, TestName = "{0} inches are {1} feet")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#027 Inches to Feet.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Inches to Feet](https://edabit.com/challenge/6FubtR25aQikQv4b6)
Published by [superturtle2010](https://edabit.com/user/xW7dMKo9tMju27Gir)

language_fundamentals math

Create a function that accepts a measurement value in inches and returns the equivalent of the measurement value in feet.

`inchesToFeet(324) ➞ 27`

`inchesToFeet(12) ➞ 1`

`inchesToFeet(36) ➞ 3`

If inches are under 12, return `0`.

12 inches = 1 foot.

### Time Complexity:
The time complexity of `inchesToFeet` is _O(1)_, or constant time. The function performs a single division operation, which is independent of the value of `inches`. Therefore, it completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameter (`inches`) and the return value (an integer). No additional memory is allocated that varies with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNWzWaKAtxtuF6JLTX-qfP6a4VMbwsCn3IrUrNPqcDnPrA9XCYaKj6IfuXHH2RFv2msFJZvnBsyW082Poe9qbwluLwvznS2LzuvYDcwFvvBs8e5SwBL2iIjGmcHZ6Wn3LBDR1yEoYq4Blm4rJiNPXyY=w489-h911-s-no-gm?authuser=0)

</details>
