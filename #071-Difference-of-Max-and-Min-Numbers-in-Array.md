# 071 Difference of Max and Min Numbers in Array

Create a function that takes an array and returns the difference between the biggest and smallest numbers.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/071%20Difference%20of%20Max%20and%20Min%20Numbers%20in%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/071%20Test.cs) | [Catalog](Home)

## Approach

Reuse the current minimum/maximum scan in Program60 instead of retaining an obsolete reference to the old task number.

The delegated scan rejects `null` and empty arrays and throws `OverflowException` if the difference cannot fit in an `int`. A singleton returns zero. The fixture checks both ordinary examples and these validation rules.

## Current implementation

The excerpt below is from `Program71`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program71
{
    public static int DifferenceMaxMin(int[] arr) => Program60.Diff(arr);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests71"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 10, 4, 1, 2, 8, 91 }, 90)]
[TestCase(new int[] { -70, 43, 34, 54, 22 }, 124)]
[TestCase(new int[] { 7 }, 0)]
[TestCase(new int[] { -7, -3, -10 }, 7)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
