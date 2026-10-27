# 104 To the Power

Create a function that takes a base number and an exponent number and returns the calculation.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/104%20To%20the%20Power.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/104%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program104`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program104
{
    public static long CalculateExponent(long number, long exponent)
    {
        if (exponent < 0)
            throw new ArgumentException("Exponent must be non-negative.");
        if (exponent == 0)
            return 1;
        long result = 1;
        while (exponent > 0)
        {
            if ((exponent & 1) == 1) // Check if exponent is odd
                result *= number;
            number *= number;
            exponent >>= 1; // Divide exponent by 2
        }
        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests104"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(5, 5, 3125)]
[TestCase(3, 3, 27)]
[TestCase(10, 10, 10000000000)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
