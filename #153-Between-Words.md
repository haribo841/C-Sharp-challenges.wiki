# 153 Between Words

Write a function that takes three string arguments (first, last, and word) returns true if word is found between first and last in the dictionary, otherwise false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/153%20Between%20Words.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/153%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program153`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program153
{
    public static bool IsBetween(string first, string last, string word)
    {
        string[] words = { first, last, word };
        Array.Sort(words); // Sort the array lexicographically

        int firstIndex = Array.IndexOf(words, first);
        int lastIndex = Array.IndexOf(words, last);
        int wordIndex = Array.IndexOf(words, word);

        return firstIndex < wordIndex && wordIndex < lastIndex;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests153"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("apple", "banana", "azure", true)]
[TestCase("bookcase", "zebra", "squid", true)]
[TestCase("shrapnel", "tapenade", "tally", true)]
[TestCase("monk", "monument", "monkey", true)]
[TestCase("oath", "ostrich", "osteoporosis", true)]
[TestCase("ostracize", "ostrich", "open", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
