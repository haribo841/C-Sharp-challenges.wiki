# 089 True Count

Create a function which returns the number of true values there are in an array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/089%20True%20Count.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/089%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program89`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program89
{
    public static int CountTrue(bool[] arr)=>arr.AsParallel().Count(value => value);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests89"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new bool[] { true, false, false, true, false }, 2)]
[TestCase(new bool[] { false, false, false, false }, 0)]
[TestCase(new bool[] { }, 0)]
[TestCase(new bool[] { false, false, true, true, false, false, false, true, true, true, true, false, true, true, false }, 8)]
[TestCase(new bool[] { true, false, true, true, false, false, false, false, false }, 3)]
[TestCase(new bool[] { false, true, true, false, true, true, false, true, false, true, false, true, false, true, false }, 8)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
