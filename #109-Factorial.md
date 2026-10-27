# 109 Factorial

Create a function that takes an integer and returns the factorial of that integer. That is, the integer multiplied by all positive lower integers.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/109%20Factorial.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/109%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program109`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program109
{
    public static int Factorial(int num)
    {
        if (num < 0) throw new ArgumentException("Factorial is not defined for negative numbers.");
        int result = 1;
        for (int i = 2; i <= num; i++)
        {
            result *= i;
        }
        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test109"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2, 2)]
[TestCase(6, 720)]
[TestCase(3, 6)]
[TestCase(12, 479001600)]
[TestCase(5, 120)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
