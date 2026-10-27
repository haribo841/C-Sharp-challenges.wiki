# 084 Triangular number

Create a function that takes a number as an argument. Add up all the numbers from 1 to the number you passed to the function. For example, if the input is 4 then your function should return 10 because 1 + 2 + 3 + 4 = 10.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/084%20Triangular%20number.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/084%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program84`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program84
{
    public static int AddUp(int num) => num * (num + 1) / 2;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests84"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(4, 10)]
[TestCase(13, 91)]
[TestCase(600, 180300)]
[TestCase(392, 77028)]
[TestCase(53, 1431)]
[TestCase(897, 402753)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
