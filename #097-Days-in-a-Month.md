# 097 Days in a Month

Create a function that takes the month and year (as integers) and returns the number of days in that month.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/097%20Days%20in%20a%20Month.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/097%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program97`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program97
{
    public static int Days(int month, int year) => DateTime.DaysInMonth(year, month);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests97"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 2018, 31)]
[TestCase(2, 2018, 28)]
[TestCase(3, 2018, 31)]
[TestCase(4, 2018, 30)]
[TestCase(5, 2018, 31)]
[TestCase(6, 2018, 30)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
