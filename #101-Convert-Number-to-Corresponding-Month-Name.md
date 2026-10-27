# 101 Convert Number to Corresponding Month Name

Create a function that takes a number (from 1 to 12) and returns its corresponding month name as a string. For example, if you're given 3 as input, your function should return "March", because March is the 3rd month.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/101%20Convert%20Number%20to%20Corresponding%20Month%20Name.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/101%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program101`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program101
{
    public static string MonthName(int num) => num is >= 1 and <= 12 ? CultureInfo.InvariantCulture.DateTimeFormat.GetMonthName(num) : "none";
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests101"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, "January")]
[TestCase(2,  "February")]
[TestCase(3,  "March")]
[TestCase(4,  "April")]
[TestCase(5,  "May")]
[TestCase(6,  "June")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
