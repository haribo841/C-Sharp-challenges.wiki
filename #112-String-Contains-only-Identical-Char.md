# 112 String Contains only Identical Char

Write a function that returns true if all characters in a string are identical and false otherwise.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/112%20String%20Contains%20only%20Identical%20Char.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/112%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program112`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program112
{
    public static bool IsIdentical(string str)
    {
        char first = str[0];
        foreach (char c in str) {
            if (c != first) return false; }
        return true;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests112"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("kkkkk", true)]
[TestCase("ckkkk", false)]
[TestCase("kkkkck", false)]
[TestCase("aabc", false)]
[TestCase("ccc", true)]
[TestCase("aabbbb", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
