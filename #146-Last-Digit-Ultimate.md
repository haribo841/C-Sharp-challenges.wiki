# 146 Last Digit Ultimate

Create a function that takes 3 numbers: a, b, c and returns true if the last digit of a * b = the last digit of c.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/146%20Last%20Digit%20Ultimate.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/146%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program146`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program146
{
    public static bool LastDig(int a, int b, int c) => a % 10 * b % 10 % 10 == c % 10;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests146"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 1, 1, true)]
[TestCase(12, 15, 10, true)]
[TestCase(15228, 9209, 72162, true)]
[TestCase(15, 1, 1, false)]
[TestCase(123, 15, 10, false)]
[TestCase(5213, 99219, 6165, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
