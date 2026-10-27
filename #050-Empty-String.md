# 050 Empty String

Create a function that returns true if a string is empty and false otherwise.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/050%20Empty%20String.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/050%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program50`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program50
{
    public static bool IsEmpty(string str) => string.IsNullOrEmpty(str);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests50"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("", true)]
[TestCase(" ", false)]
[TestCase("            ", false)]
[TestCase("38215", false)]
[TestCase("afjabsdf", false)]
[TestCase("!?@&", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#044 Empty String.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Is the String Empty?](https://edabit.com/challenge/eTB4wZCdAykJ6n9pQ)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

language_fundamentals strings validation

Create a function that returns `true` if a string is empty and `false` otherwise.

`isEmpty("") ➞ true`

`isEmpty(" ") ➞ false`

`isEmpty("a") ➞ false`

A string containing only whitespaces `" "` does **not** count as empty.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. Checking the length of a string (`str.Length == 0`) is a constant-time operation, as the length property is stored and accessed in _O(1)_ time. Not using `Length`, mean manual iterating and this makes _O(n)_, unless we are using `IsNullOrEmpty`.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not require additional space that grows with input size; it only uses a constant amount of space for the parameters and return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPiTLWXGNJLjFHR0l6xS80xU4XSS7LUaBZOiENrFD3GTYKyEUU3usMlDookgQldO2ta5uFOKo4mBKYKRHx9HwsGv5bB0GwLrThBfYIf61boAqqg7dNmb4WZw6zQT7urldtPqsmzwdKKveXvfpTB9nGT=w482-h911-s-no-gm?authuser=0)

</details>
