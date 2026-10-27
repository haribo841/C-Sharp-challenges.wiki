# 114 Same Case

Create a function that returns true if an input string contains only uppercase or only lowercase letters.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/114%20Same%20Case.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/114%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program114`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program114
{
    public static bool SameCase(string str) => str is string input && (input.Length == input.Count(char.IsUpper) || input.Length == input.Count(char.IsLower));
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests114"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("HELLO", true)]
[TestCase("HEllo", false)]
[TestCase("mArmALadE",  false)]
[TestCase("marmalade", true)]
[TestCase("MARMALADE", true)]
[TestCase("ketchUP", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
