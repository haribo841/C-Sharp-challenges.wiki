# 140 Xs and Os Nobody Knows

Create a function that takes a string, checks if it has the same number of x's and o's and returns either true or false. Return a boolean value (true or false). Return true if the amount of x's and o's are the same. Return false if they aren't the same amount. The string can contain any character. When "x" and "o" are not in the string, return true.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/140%20Xs%20and%20Os%20Nobody%20Knows.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/140%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program140`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program140
{
    public static bool XO(string str)
    {
        int xCounter = 0;
        int oCounter = 0;
        foreach (char c in str)
        {
            if (c is 'x' or 'X') xCounter++;
            if (c is 'o' or 'O') oCounter++;
        }
        return xCounter == oCounter;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests140"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("ooxx", true)]
[TestCase("xooxx", false)]
[TestCase("ooxXm", true)]
[TestCase("zpzpzpp", true)]
[TestCase("zzoo", false)]
[TestCase("Xo", true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
