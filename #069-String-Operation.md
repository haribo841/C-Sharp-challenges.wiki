# 069 String Operation

Create a function that takes two numbers and a mathematical operator and returns the result.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/069%20String%20Operation.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/069%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program69`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program69
{
    public static int Calculate(int num1, int num2, string operation) => operation switch
    {
        string n when n == "+" => num1 + num2,
        string n when n == "-" => num1 - num2,
        string n when n == "*" => num1 * num2,
        string n when n == "%" => num1 % num2,
        string n when n == "/" => num1 / num2,
        _ => 0
    };
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests69"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(24, 100, "-", -76)]
[TestCase(-20, -30, "+", -50)]
[TestCase(38, 3, "*", 114)]
[TestCase(49, 5, "%", 4)]
[TestCase(1500, 5, "/", 300)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
