# 152 Vowel Replacer

Create a function that replaces all the vowels in a string with a specified character.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/152%20Vowel%20Replacer.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/152%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program152`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program152
{
    public static string ReplaceVowels(string str, string ch)
    {
        string pattern = "[aeiouy]";
        Regex regex = new Regex(pattern, RegexOptions.None, TimeSpan.FromSeconds(1));
        return regex.Replace(str, ch);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests152"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("the aardvark", "#", "th# ##rdv#rk")]
[TestCase("minnie mouse", "?", "m?nn?? m??s?")]
[TestCase("shakespeare", "*", "sh*k*sp**r*")]
[TestCase("all is fair in love and war", "<", "<ll <s f<<r <n l<v< <nd w<r")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
