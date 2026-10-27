# 156 Find the Missing Number

Create a function that takes an array of numbers between 1 and 10 (excluding one number) and returns the missing number.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/156%20Find%20the%20Missing%20Number.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/156%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program156`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program156
{
    public static int MissingNum(int[] arr)
    {
        int[] completeSequence = Enumerable.Range(1, 10).ToArray(); // Complete sequence from 1 to 10
        var missingNumbers = completeSequence.Except(arr); // Find the missing number(s)

        return missingNumbers.FirstOrDefault(); // Return the first missing number found
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests156"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4, 6, 7, 8, 9, 10 }, 5)]
[TestCase(new int[] { 7, 2, 3, 6, 5, 9, 1, 4, 8 }, 10)]
[TestCase(new int[] { 7, 2, 3, 9, 4, 5, 6, 8, 10 }, 1)]
[TestCase(new int[] { 10, 5, 1, 2, 4, 6, 8, 3, 9 }, 7)]
[TestCase(new int[] { 1, 7, 2, 4, 8, 10, 5, 6, 9 }, 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
