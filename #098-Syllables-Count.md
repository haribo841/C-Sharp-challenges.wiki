# 098 Syllables Count

Create a function that counts the number of syllables a word has. Each syllable is separated with a dash -.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/098%20Syllables%20Count.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/098%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program98`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program98
{
    public static int NumberSyllables(string word)
    {
        int syllableCount = 1; // Initialize to 1 because a single-word input has at least 1 syllable
        foreach (char c in word)
        {
            if (c == '-') syllableCount++;
        }
        return syllableCount;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests98"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("buf-fet", 2)]
[TestCase("beau-ti-ful", 3)]
[TestCase("mon-u-men-tal", 4)]
[TestCase("on-o-mat-o-poe-ia", 6)]
[TestCase("o-ver-ly", 3)]
[TestCase("pas-try", 2)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
