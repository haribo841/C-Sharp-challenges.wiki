# 141 Alphabet Soup

Create a function that takes a string and returns a string with its letters in alphabetical order.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/141%20Alphabet%20Soup.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/141%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program141`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program141
{
    public static string AlphabetSoup(string str)
    {
        char[] x = str.ToCharArray();
        Array.Sort(x);
        return new string(x);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests141"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("hello", "ehllo")]
[TestCase("edabit", "abdeit")]
[TestCase("hacker", "acehkr")]
[TestCase("geek", "eegk")]
[TestCase("javascript", "aacijprstv")]
[TestCase("credibility", "bcdeiiilrty")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
