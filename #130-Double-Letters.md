# 130 Double Letters

Create a function that takes a word and returns true if the word has two consecutive identical letters.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/130%20Double%20Letters.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/130%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program130`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program130
{
    public static bool DoubleLetters(string word)
    {
        bool result = false;
        char[] chars = word.ToCharArray();
        for (int i = 0; i < chars.Length - 1; i++)
        {
            if (chars[i] == chars[i+1]) { result = true; break; }
        }
        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests130"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("loop", true)]
[TestCase("meeting", true)]
[TestCase("yummy", true)]
[TestCase("toodles", true)]
[TestCase("droop", true)]
[TestCase("loot", true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
