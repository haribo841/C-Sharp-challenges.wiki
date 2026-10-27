# 090 Arguments Count

Create a method that returns the number of arguments it was called with.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/090%20Arguments%20Count.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/090%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program90`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program90
{
    public static int NumArgs(params object[] p) => p.Length;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests90"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new object[] { "tt" }, 1)]
[TestCase(new object[] { "lama", "tiger", 6 }, 3)]
[TestCase(new object[] { "love" }, 1)]
[TestCase(new object[] { 1, 3, 3 }, 3)]
[TestCase(new object[] { new int[] { 1 }, 3, "ygg" }, 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
