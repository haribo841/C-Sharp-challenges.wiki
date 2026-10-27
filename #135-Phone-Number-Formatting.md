# 135 Phone Number Formatting

Create a function that takes an array of 10 numbers (between 0 and 9) and returns a string of those numbers formatted as a phone number (e.g. (555) 555-5555).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/135%20Phone%20Number%20Formatting.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/135%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program135`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program135
{
    public static string FormatPhoneNumber(int[] numbers) =>
       $"({numbers[0]}{numbers[1]}{numbers[2]}) " +
       $"{numbers[3]}{numbers[4]}{numbers[5]}-" +
       $"{numbers[6]}{numbers[7]}{numbers[8]}{numbers[9]}";
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests135"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 0 }, "(123) 456-7890")]
[TestCase(new int[] { 5, 1, 9, 5, 5, 5, 4, 4, 6, 8 }, "(519) 555-4468")]
[TestCase(new int[] { 3, 4, 5, 5, 0, 1, 2, 5, 2, 7 }, "(345) 501-2527")]
[TestCase(new int[] { 6, 6, 2, 5, 8, 8, 7, 0, 4, 3 }, "(662) 588-7043")]
[TestCase(new int[] { 5, 1, 0, 2, 6, 6, 3, 5, 8, 3 }, "(510) 266-3583")]
[TestCase(new int[] { 4, 9, 7, 8, 8, 9, 1, 0, 1, 5 }, "(497) 889-1015")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
