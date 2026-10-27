# 107 Shuffle the Name

Create a function that accepts a string (of a person's first and last name) and returns a string with the first and last name swapped.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/107%20Shuffle%20the%20Name.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/107%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program107`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program107
{
    public static string NameShuffle(string str)
    {
        int spaceIndex = str.IndexOf(' ');
        if (spaceIndex != -1)
        {
            string firstName = str[..spaceIndex];
            string lastName = str[(spaceIndex + 1)..];
            return lastName + " " + firstName;
        }
        return str; // If there's no space, return the original string
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests107"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Donald Trump", "Trump Donald")]
[TestCase("Rosie O'Donnel", "O'Donnel Rosie")]
[TestCase("Seymour Butts", "Butts Seymour")]
[TestCase("Ebony Greene", "Greene Ebony")]
[TestCase("Ken Kennedy", "Kennedy Ken")]
[TestCase("Allison Gonzalez", "Gonzalez Allison")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
