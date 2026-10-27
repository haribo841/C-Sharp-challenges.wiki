# 047 Free Coffee Cups

For each of the 6 coffee cups I buy, I get a 7th cup free. In total, I get 7 cups. Create a function that takes n cups bought and return the total number of cups I would get.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/047%20Free%20Coffee%20Cups.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/047%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program47`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program47
{
    public static int TotalCups(int n) => n + n / 6;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests47"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(6, 7)]
[TestCase(3, 3)]
[TestCase(7, 8)]
[TestCase(12, 14)]
[TestCase(213, 248)]
[TestCase(16, 18)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#041 Free Coffee Cups.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Free Coffee Cups](https://edabit.com/challenge/YwTM9ykfLskximA4h)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algorithms logic math numbers

For each of the 6 coffee cups I buy, I get a 7th cup free. In total, I get 7 cups. Create a function that takes `n` cups bought and return the total number of cups I would get.

`TotalCups(6) ➞ 7`

`TotalCups(12) ➞ 14`

`TotalCups(213) ➞ 248`

Number of cups I bought + number of cups I got for free.

Only valid inputs will be given.

### Time Complexity:
The time complexity of this function is _O(1)_. The calculation involves basic arithmetic operations and integer division, which are constant-time operations.

### Space Complexity:
The time complexity of this function is _O(1)_. Only a single integer value is stored, with no additional data structures required.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczM-j-dCoWNsMTwli04l-rbabJuDAm65N2LaDIsHvPxWmJO1dVRLyUcgzMQFYFlVem3qSX6s4kXx0LD9MTpI-sVIR1t6l0KjyhG7KPeteXr3rOE1fWpJ5AykZmX7qSyKNtodN70jRqRu-y0eySB8Rp7u=w352-h911-s-no-gm?authuser=0)

</details>
