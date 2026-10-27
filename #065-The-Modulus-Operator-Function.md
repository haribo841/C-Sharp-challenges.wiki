# 065 The Modulus Operator Function

Create a function that will work as the modulus operator % without using the modulus operator. The modulus operator is a way to determine the remainder of a division operation. Instead of returning the result of the division, the modulo operation returns the whole number remainder.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/065%20The%20Modulus%20Operator%20Function.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/065%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program65`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program65
{
    public static int Mod(int a, int b) => a - b * (a / b);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests65"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(0, 3, 0)]
[TestCase(1, 3, 1)]
[TestCase(5, 3, 2)]
[TestCase(4, 5, 4)]
[TestCase(218, 5, 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [The Modulus Operator Function](https://edabit.com/challenge/wtK6jn7J7ACxP9yeM)
Published by [Einy](https://edabit.com/user/5f6oSeq4r5WTXLdCQ)

functional_programming

Create a function that will work as the modulus operator `%` without using the modulus operator. The modulus operator is a way to determine the remainder of a division operation. Instead of returning the result of the division, the modulo operation returns the whole number remainder.

`mod(5, 2) ➞ 1`

`mod(218, 5) ➞ 3`

`mod(6, 3) ➞ 0`

Don't use the `%` operator to return the results.

### Time Complexity:
The time complexity of this function is _O(1)_ since the calculation involves a fixed number of arithmetic operations.

### Space Complexity:
The time complexity of this function is _O(1)_, as no additional data structures or memory are used.
![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOC7vn85QRhyXIcsS97UblWghieP4OpqPbPeCJ4Odlo0evR0tDcUoH7iTQhmEwzXWLsXGibXbKn8VMJG290-Z2NVPDrwkOndyif0bLv4HR_n9tVwoCu49n8y4ZSU9f0ctlCl5rXGrIzb93XqI891P74=w1101-h911-s-no-gm?authuser=4)

</details>
