# 125 Date Format

Create a function that converts a date formatted as MM/DD/YYYY to YYYYDDMM.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/125%20Date%20Format.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/125%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program125`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program125
{
    public static string FormatDate(string date)
    {
        string year = date[6..];
        string day = date.Substring(3, 2);
        string month = date[..2];
        return year+day+month;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests125"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("11/12/2019", "20191211")]
[TestCase("12/31/2019", "20193112")]
[TestCase("01/15/2019", "20191501")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
