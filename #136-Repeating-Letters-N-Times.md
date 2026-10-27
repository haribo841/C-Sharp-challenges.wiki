# 136 Repeating Letters N Times

Create a function that repeats each character in a string n times.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/136%20Repeating%20Letters%20N%20Times.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/136%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program136`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program136
{
    public static string Repeat(string str, int num)
    {
        StringBuilder result = new();
        foreach (char c in str)
        {
            for (int i = 0; i < num; i++)
            {
                result.Append(c);
            }
        }
        return result.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests136"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("mice", 5, "mmmmmiiiiiccccceeeee")]
[TestCase("hello", 3, "hhheeellllllooo")]
[TestCase("stop", 1, "stop")]
[TestCase("tomato", 2, "ttoommaattoo")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
