# 099 Hurdle Jump

Create a function that takes an array of hurdle heights and a jumper's jump height, and determine whether or not the hurdler can clear all the hurdles. A hurdler can clear a hurdle if their jump height is greater than or equal to the hurdle height.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/099%20Hurdle%20Jump.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/099%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program99`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program99
{
    public static bool HurdleJump(int[] hurdles, int jumpHeight) => hurdles.All(hurdle => hurdle <= jumpHeight);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests99"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4, 5 }, 5, true)]
[TestCase(new int[] { 5, 5, 3, 4, 5 }, 3, false)]
[TestCase(new int[] { 5, 4, 5, 6 }, 10, true)]
[TestCase(new int[] { 1, 2, 1 }, 1, false)]
[TestCase(new int[] { 3, 3, 3 }, 4, true)]
[TestCase(new int[] { 4, 4 }, 3, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
