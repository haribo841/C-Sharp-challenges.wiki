# 134 Reverse and Capitalize

Create a function that takes a string of lowercase characters and returns that string reversed and in upper case.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/134%20Reverse%20and%20Capitalize.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/134%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program134`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program134
{
    public static string ReverseCapitalize(string str) => Program132.Reverse(str.ToUpper());//Invariant());
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests134"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("edabit", "TIBADE")]
[TestCase("abc", "CBA")]
[TestCase("hellothere", "EREHTOLLEH")]
[TestCase("input", "TUPNI")]
[TestCase("indubitably", "YLBATIBUDNI")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
