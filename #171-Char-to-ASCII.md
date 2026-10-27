# 171 Char to ASCII

Create a function that returns the ASCII value of the passed in character.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/171%20Char%20to%20ASCII.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/171%20Test.cs) | [Catalog](Home)

## Approach

Convert the input character to its integer character code. The supplied ASCII examples exercise the ASCII subset of C# characters.

## Current implementation

The excerpt below is from `Program171`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program171
{
    public static int CharToASCII(char ch) => ch;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests171"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase('E', 69)]
[TestCase('d', 100)]
[TestCase('a', 97)]
[TestCase('b', 98)]
[TestCase('i', 105)]
[TestCase('t', 116)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#058 Char to ASCII.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Char-to-ASCII](https://edabit.com/challenge/3mFk6gzjcrjN2Hruu)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algorithms numbers strings

Create a function that returns the ASCII value of the passed in character.

`CharToASCII('S') ➞ 83`

`CharToASCII('m') ➞ 109`

`CharToASCII('1') ➞ 49`

`CharToASCII('a') ➞ 97`

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. Converting a character to its ASCII (or Unicode) integer representation is a constant-time operation and does not depend on the size of any input.

### Space Complexity:
The space complexity is _O(1)_. The function uses a constant amount of space, storing only the input character and returning a single integer value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:An59Z0Xu)

//Create a function that returns the ASCII value of the passed in character.

</details>
