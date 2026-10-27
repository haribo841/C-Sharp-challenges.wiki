# 064 String to Integer and Vice Versa

Write two functions: 1. toInt() : A function to convert a string to an integer. 2. toStr() : A function to convert an integer to a string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/064%20String%20to%20Integer%20and%20Vice%20Versa.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/064%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program64`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program64
{
    public static int ToInt(string str) => int.Parse(str);
    public static string ToStr(int num) => num.ToString();
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests64"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("37", 37)]
[TestCase("113", 113)]
[TestCase("5", 5)]
[TestCase("5231", 5231)]
[TestCase(37, "37")]
[TestCase(113, "113")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [String to Integer and Vice Versa](https://edabit.com/challenge/h7j7rTifpx7tBbzGC)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals strings

Write two functions:
1. `toInt()` : A function to convert a string to an integer.
2. `toStr()` : A function to convert an integer to a string.

`toInt("77") ➞ 77`

`toInt("532") ➞ 532`

`toStr(77) ➞ "77"`

`toStr(532) ➞ "532"`

Don't forget to `return` the result.

### Time Complexity:

**1.** `toInt(string str)`
* The `int.Parse()` method parses a string representation of an integer.
* Parsing involves traversing all characters in the string to compute the integer value.
* If the input string has 𝑛 characters, the complexity is: _O(n)_, where 𝑛 is the length of the string.

**2.** `toStr(int num)`
* The `ToString()` method converts an integer to its string representation.
* This involves calculating digits and creating the string representation.
* The number of digits in an integer 𝑛 is _O(log n)_, which is proportional to the length of the output string.

### Space Complexity:
**1.** `toInt(string str)`
* Parsing requires temporary storage for the input string and integer conversion.
*  _O(1)_, since no additional data structures are used beyond the input.

**2.** `toStr(int num)`
* Conversion to a string requires space proportional to the number of digits in the integer, so _O(log n)_.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:gVRouB1K)
Approach 1 for toStr():
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:8wrimiET)
Approach 2 for toStr():
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:TYdARXNh)

</details>
