# 014 Sum of Polygon Angles

Given an n-sided regular polygon n, return the total sum of internal angles (in degrees).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/014%20Sum%20of%20Polygon%20Angles.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/014%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program14`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program14
{
    public static int SumPolygon(int num) => (num - 2) * 180;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests14"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(21, 3420, TestName = "{0} sided polygon should have total sum of {1} degrees")]
[TestCase(22, 3600, TestName = "{0} sided polygon should have total sum of {1} degrees")]
[TestCase(3, 180, TestName = "{0} sided polygon should have total sum of {1} degrees")]
[TestCase(4, 360, TestName = "{0} sided polygon should have total sum of {1} degrees")]
[TestCase(5, 540, TestName = "{0} sided polygon should have total sum of {1} degrees")]
[TestCase(6, 720, TestName = "{0} sided polygon should have total sum of {1} degrees")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Sum of Polygon Angles](https://edabit.com/challenge/jkK6QYQeokdRFPCi7)
Published by [Werdna](https://edabit.com/user/buX4mCQhtXCfBjeno)

functional_programming math numbers

Given an n-sided regular polygon `n`, return the total **sum of internal angles** (in degrees).

`SumPolygon(3) ➞ 180`

`SumPolygon(4) ➞ 360`

`SumPolygon(6) ➞ 720`

`n` will always be greater than 2.

The formula **(n - 2) x 180** gives the sum of all the measures of the angles of an **n-sided** polygon.

### Time Complexity:
The time complexity of the `sumPolygon` function is  _O(1)_.
Calculating the internal angle sum involves a single arithmetic operation: subtracting 2 from `num` and then multiplying by 180. This does not depend on the size of `num`, so the function will always execute in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameter num and the return value (an integer). No additional space is required that varies with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMUO3TCQ-Sk1xcpRrc-4DOF6J6ZAg46yTAmqrd8Ep-QJXdAzjMxrEvDQBhOWtsLuYsJdeUZIDRmG5PDpTmzZ_Nqc25XX7yJQj0idBzMYuVqAzh24Wrrs8eyVl3NAUShFBRGB84zhCfthRqdlaeT_KZX=w1429-h911-s-no-gm?authuser=4)

</details>
