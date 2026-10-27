# 082 First and Last Elements in an Array

Create a function that takes an array of values and returns the first and last values in a new array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/082%20First%20and%20Last%20Elements%20in%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/082%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program82`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program82
{
    public static object[] FirstLast(object[] values)
    {
        object[] result = new object[2];
        result[0] = values[0];
        result[1] = values[^1];
        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests82"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new object[] { 5, 10, 15, 20, 25 }, new object[] { 5, 25 })]
[TestCase(new object?[] { "edabit", 13, null, false, true }, new object[] { "edabit", true })]
[TestCase(new object?[] { "", 4, "6", "hello", null }, new object?[] { "", null })]
[TestCase(new object[] { "hello", "edabit", "dot", "com" }, new object[] { "hello", "com" })]
[TestCase(new object[] { 3, 2, 1 }, new object[] { 3, 1 })]
[TestCase(new object[] { "one", "two" }, new object[] { "one", "two" })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
