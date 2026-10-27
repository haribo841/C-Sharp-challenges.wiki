# 150 Introduction to Recursion

The recursive function for this challenge should return the factorial of an inputted integer.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/150%20Introduction%20to%20Recursion.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/150%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program150`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program150
{
    public static int Factorial(int num) => num > 1 ? num * Factorial(num - 1) : 1;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests150"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(7, 5040)]
[TestCase(1, 1)]
[TestCase(9, 362880)]
[TestCase(2, 2)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
