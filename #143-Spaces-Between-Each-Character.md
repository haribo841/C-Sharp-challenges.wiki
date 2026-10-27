# 143 Spaces Between Each Character

Create a function that takes a string and returns a string with spaces in between all of the characters.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/143%20Spaces%20Between%20Each%20Character.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/143%20Test%20.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program143`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program143
{
    public static string SpaceMeOut(string str)
    {
        StringBuilder result = new();
        foreach (char c in str)
        {
                result.Append(c);
                result.Append(' ');
        }
        result.Length--;
        return result.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests143"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("space", "s p a c e")]
[TestCase("far out", "f a r   o u t")]
[TestCase("elongated musk", "e l o n g a t e d   m u s k")]
[TestCase("long", "l o n g")]
[TestCase("123", "1 2 3")]
[TestCase("a1b2c3", "a 1 b 2 c 3")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
