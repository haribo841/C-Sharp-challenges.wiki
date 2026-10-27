# 085 Sum of Cubes

Create a function that takes in an array of numbers and returns the sum of its cubes.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/085%20Sum%20of%20Cubes.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/085%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program85`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program85
{
    public static int CubesSum(int[] nums_arr) => nums_arr.Sum(num => num * num * num);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests85"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 5, 9 }, 855)]
[TestCase(new int[] { 3, 4, 5 }, 216)]
[TestCase(new int[] { 1, 1, 1 }, 3)]
[TestCase(new int[] { 32 }, 32768)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
