# 131 Modifying the Last Character

Create a function which makes the last character of a string repeat n number of times.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/131%20Modifying%20the%20Last%20Character.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/131%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program131`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program131
{
    public static string ModifyLast(string str, int n)
    {
        if (str.Length == 0 || n <= 0) return str; // No modification needed
        char lastChar = str[^1];
        StringBuilder modified = new(str.Length + n - 1);
        // Append the initial characters
        modified.Append(str);
        // Append the repeated last character
        for (int i = 1; i < n; i++)
        {
            modified.Append(lastChar);
        }
        return modified.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests131"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Hello", 3, "Hellooo")]
[TestCase("hey", 6, "heyyyyyy")]
[TestCase("plsssss!1!", 5, "plsssss!1!!!!!")]
[TestCase("gr", 2, "grr")]
[TestCase("excuse me what?", 5, "excuse me what?????")]
[TestCase("123", 5, "1233333")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
