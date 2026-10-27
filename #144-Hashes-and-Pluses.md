# 144 Hashes and Pluses

Create a function that returns the number of hashes and pluses in a string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/144%20Hashes%20and%20Pluses.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/144%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program144`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program144
{
    public static int[] HashPlusCount(string s)
    {
        int[] result = { 0, 0 };
        foreach (char c in s)
        {
            if (c == '#') result[0]++;
            if (c == '+') result[1]++;
        }
        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests144"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("#", new int[] { 1, 0 })]
[TestCase("+++++++", new int[] { 0, 7 })]
[TestCase("++", new int[] { 0, 2 })]
[TestCase("#+#+", new int[] { 2, 2 })]
[TestCase("###+", new int[] { 3, 1 })]
[TestCase("##+++#", new int[] { 3, 3 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
