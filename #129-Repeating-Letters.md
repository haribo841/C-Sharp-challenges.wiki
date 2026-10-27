# 129 Repeating Letters

Create a function that takes a string and returns a string in which each character is repeated once.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/129%20Repeating%20Letters%20.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/129%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program129`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program129
{
    public static string DoubleChar(string str)
    {
        StringBuilder result = new();
        foreach (char c in str)
        {
            result.Append(c);
            result.Append(c);
        }
        return result.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests129"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("String", "SSttrriinngg")]
[TestCase("Hello World!", "HHeelllloo  WWoorrlldd!!")]
[TestCase("1234!_ ", "11223344!!__  ")]
[TestCase("##^&%%*&%%$#@@!", "####^^&&%%%%**&&%%%%$$##@@@@!!")]
[TestCase("scandal", "ssccaannddaall")]
[TestCase("economics", "eeccoonnoommiiccss")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
