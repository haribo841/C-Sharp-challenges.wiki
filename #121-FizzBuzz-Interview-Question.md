# 121 FizzBuzz Interview Question

Create a function that takes a number as an argument and returns "Fizz", "Buzz" or "FizzBuzz".

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/121%20FizzBuzz%20Interview%20Question.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/121%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program121`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program121
{
    public static string FizzBuzz(int n)
    {
        if (n % 15 == 0)
            return "FizzBuzz";
        if (n % 5 == 0)
            return "Buzz";
        if (n % 3 == 0)
            return "Fizz";
        return n.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests121"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(3, "Fizz")]
[TestCase(5, "Buzz")]
[TestCase(15, "FizzBuzz")]
[TestCase(98, "98")]
[TestCase(10, "Buzz")]
[TestCase(4, "4")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
