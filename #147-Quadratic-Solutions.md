# 147 Quadratic Solutions

A quadratic equation a x^2 + b x + c = 0 has either 0, 1, or 2 distinct solutions for real values of x. Given a, b and c, you should return the number of solutions to the equation.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/147%20Quadratic%20Solutions.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/147%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program147`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program147
{
    public static int Solutions(int a, int b, int c)
    {
        decimal discriminant = (decimal)b * b - 4m * a * c;
        if (discriminant < 0)
            return 0;
        return discriminant == 0 ? 1 : 2;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests147"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 0, -1, 2)]
[TestCase(1, 0, 0, 1)]
[TestCase(1, 0, 1, 0)]
[TestCase(200, 420, 800, 0)]
[TestCase(200, 420, -800, 2)]
[TestCase(1000, 1000, 0, 2)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
