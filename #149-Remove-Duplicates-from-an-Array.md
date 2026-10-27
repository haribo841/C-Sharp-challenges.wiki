# 149 Remove Duplicates from an Array

Create a function that takes an array of items, removes all duplicate items and returns a new array in the same sequential order as the old array (minus duplicates).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/149%20Remove%20Duplicates%20from%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/149%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program149`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program149
{
    public static object[] RemoveDups(object[] str)
    {
        return str.Distinct().ToArray();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests149"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new object[] { "John", "Taylor", "John" }, new object[] { "John", "Taylor" })]
[TestCase(new object[] { "John", "Taylor", "John", "john" }, new object[] { "John", "Taylor", "john" })]
[TestCase(new object[] { "javascript", "python", "python", "ruby", "javascript", "c", "ruby" }, new object[] { "javascript", "python", "ruby", "c" })]
[TestCase(new object[] { 1, 2, 2, 2, 3, 2, 5, 2, 6, 6, 3, 7, 1, 2, 5 }, new object[] { 1, 2, 3, 5, 6, 7 })]
[TestCase(new object[] { "#", "#", "%", "&", "#", "$", "&" }, new object[] { "#", "%", "&", "$" })]
[TestCase(new object[] { 3, "Apple", 3, "Orange", "Apple" }, new object[] { 3, "Apple", "Orange" })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
