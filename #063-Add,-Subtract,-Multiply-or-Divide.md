# 063 Add, Subtract, Multiply or Divide

Write a function that takes two numbers and returns if they should be added, subtracted, multiplied or divided to get 24. If none of the operations can give 24, return "none".

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/063%20Add%2C%20Subtract%2C%20Multiply%20or%20Divide.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/063%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program63`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program63
{
    public static string Operation(int num1, int num2) => 24 switch
    {
        int n when n == num1 + num2 => "added",
        int n when n == num1 - num2 => "subtracted",
        int n when n == num1 * num2 => "multiplied",
        int n when n == num1 / num2 => "divided",
        _ => "none"
    };
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test63"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(12, 12, "added")]
[TestCase(100, 76, "subtracted")]
[TestCase(6, 4, "multiplied")]
[TestCase(528, 22, "divided")]
[TestCase(10, 12, "none")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Add, Subtract, Multiply or Divide?](https://edabit.com/challenge/s9tefkuARCqzT3vpo)
Published by [JJCUBER](https://edabit.com/user/eEyuiHGDmjdMbfwPp)

math numbers

Write a function that takes two numbers and returns if they should be added, subtracted, multiplied or divided to get 24. If none of the operations can give 24, return `"none"`.

`Operation(15, 9) ➞ "added"`

`Operation(26, 2) ➞ "subtracted"`

`Operation(11, 11) ➞ "none"`

Only integers are used as test input.

Numbers should be added, subtracted, divided or multiplied in the order they appear in the parameters.

The function should return either `"added"`, `"subtracted"`, `"divided"`, `"multiplied"` or `"none"`.

### Time Complexity:
The time complexity is _O(1)_. The function performs a constant number of basic arithmetic operations: addition, subtraction, multiplication, and division. Each operation is _O(1)_ and executed at most once.

### Space Complexity:
The space complexity is _O(1)_. No additional space is used apart from a few fixed-size variables.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:nmAeykFq)

</details>
