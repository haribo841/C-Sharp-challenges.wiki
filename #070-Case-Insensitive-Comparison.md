# 070 Case Insensitive Comparison

Write a function that validates whether two strings are identical and make it case insensitive.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/070%20Case%20Insensitive%20Comparison.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/070%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program70`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program70
{
    public static bool Match(string s1, string s2) => s1.ToLower() == s2.ToLower();
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests70"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("hello", "hELLo", true)]
[TestCase("hey", "hey", true)]
[TestCase("venom", "VENOM", true)]
[TestCase("maGIciAN", "magician", true)]
[TestCase("stupIFy", "stupifY", true)]
[TestCase("bald", "blad", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
