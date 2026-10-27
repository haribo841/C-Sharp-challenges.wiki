# 048 Concatenate First and Last Name into One String

Given two strings, firstName and lastName, return a single string in the format "last, first".

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/048%20Concatenate%20First%20and%20Last%20Name%20into%20One%20String.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/048%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program48`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program48
{
    public static string ConcatName(string firstName, string lastName) => string.Concat(lastName, ", ", firstName);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests48"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("John", "Doe", "Doe, John")]
[TestCase("First", "Last", "Last, First")]
[TestCase("A", "B", "B, A")]
[TestCase(",", ",", ",, ,")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#042 Concatenate First and Last Name into One String.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Concatenate First and Last Name into One String](https://edabit.com/challenge/M3mkWXeX4YDun8R2r)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

formatting language_fundamentals strings

Given two strings, `firstName` and `lastName`, return a single string in the format "last, first".

`ConcatName("First", "Last") ➞ "Last, First"`

`ConcatName("John", "Doe") ➞ "Doe, John"`

`ConcatName("Mary", "Jane") ➞ "Jane, Mary"`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(n+m)_. Let 𝑛 be the length of `firstName` and 𝑚 the length of `lastName`.
String concatenation in C# creates a new string, which requires copying the characters from `lastName`, `", "`, and `firstName` into the new string.
Therefore, the time complexity is  _O(n+m)_ as it depends on the length of the input strings.

### Space Complexity:
The time complexity of this function is _O(n+m)_. Only a single integer value is stored, with no additional data structures required.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczM09psONBR1oli-X6mV1tzm1Vmw4mXHtYF3Vba4JOmlU8mUZm8x_DThdjB0WR1Yd8M6Gsmq2nAAHXGCa_4bfuHyO6-3joXpIKbjmi_8L3bsAhmpRtAX59FSi5oIkufERYOo5AZv1JEOS7QjsLFsIdQl=w377-h911-s-no-gm?authuser=0)

</details>
