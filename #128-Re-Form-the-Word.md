# 128 Re-Form the Word

A word has been split into a left part and a right part. Re-form the word by adding both halves together, changing the first character to an uppercase letter.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/128%20Re-Form%20the%20Word.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/128%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program128`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program128
{
    public static string GetWord(string left, string right)
    {
        StringBuilder result = new(left.Length + right.Length + 1);
        result.Append(char.ToUpper(left[0]));
        result.Append(left.AsSpan(1));//result.Append(left[1..]);
        result.Append(right);
        return result.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests128"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("maga", "zine", "Magazine")]
[TestCase("reli", "able", "Reliable")]
[TestCase("impl", "icit", "Implicit")]
[TestCase("docu", "ment", "Document")]
[TestCase("oppo", "site", "Opposite")]
[TestCase("offi", "cial", "Official")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
