# 126 Stuttering Function

Write a function that stutters a word as if someone is struggling to read it. The first two letters are repeated twice with an ellipsis ... and space after each, and then the word is pronounced with a question mark ?.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/126%20Stuttering%20Function.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/126%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program126`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program126
{
    public static string Stutter(string word)
    {
        string a = word[..2];
        string b = "... ";
        return a + b + a + b + word + "?";
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests126"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("increasing", "in... in... increasing?")]
[TestCase("adventures", "ad... ad... adventures?")]
[TestCase("enticing", "en... en... enticing?")]
[TestCase("unacceptable", "un... un... unacceptable?")]
[TestCase("accountable", "ac... ac... accountable?")]
[TestCase("incredible", "in... in... incredible?")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
