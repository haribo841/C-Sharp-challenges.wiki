# 056 Number Even or Odd

Create a function that takes a number as an argument and returns "even" for even numbers and"odd" for odd numbers.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/056%20Number%20Even%20or%20Odd.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/056%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program56`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program56
{
    public static string IsEvenOrOdd(int num) => num % 2 == 0 ? "even" : "odd";
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests56"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(3, "odd")]
[TestCase(0, "even")]
[TestCase(7, "odd")]
[TestCase(12, "even")]
[TestCase(6474, "even")]
[TestCase(563, "odd")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#050 Number Even or Odd.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Is the Number Even or Odd?](https://edabit.com/challenge/kDiiPsskTgBTHxG43)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

conditions math numbers validation

Create a function that takes a number as an argument and returns `"even"` for even numbers and `"odd"` for odd numbers.

`isEvenOrOdd(3) ➞ "odd"`

`isEvenOrOdd(146) ➞ "even"`

`isEvenOrOdd(19) ➞ "odd"`

Dont forget to `return` the result.

Input will always be a valid integer.

Expect negative integers (whole numbers).

Tests are case sensitive (return `"even"` or `"odd"` in lowercase).

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a constant number of operations (modulus operation and conditional check).

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for the parameter `num` and the return value (`"even"` or `"odd"`), regardless of the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczP95kOaXamP7EsBv5tmA1EaorY9TwPYmAQNXnV8XOW0C3EvPFRdZE5i2k7UUdGgzSDWbzHUCh-F1tAtDLtKgsj5_vtndmlrInedx9cOHj5oON_rvxZk5bvX0iS-mcJt8c2sNyBiZKhn52Zqax5bYTZn=w569-h911-s-no-gm?authuser=0)

</details>
