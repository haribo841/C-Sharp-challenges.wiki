# 151 Palindrome

Given a word, create a function that checks whether it is a palindrome.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/151%20Palindrome.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/151%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program151`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program151
{
    public static bool CheckPalindrome(string str)
    {
        if (string.IsNullOrEmpty(str))
            return false;

        string reversed = new string(str.Reverse().ToArray());
        return str.Equals(reversed);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests151"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("mom", true)]
[TestCase("scary", false)]
[TestCase("reviver", true)]
[TestCase("stressed", false)]
[TestCase("good", false)]
[TestCase("refer", true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
