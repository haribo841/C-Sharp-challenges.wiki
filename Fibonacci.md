# Fibonacci

An educational recursive Fibonacci implementation. Negative indices throw an argument exception; the sequence method includes the requested final index. The implementation uses int values and is intended for small examples, not large-index performance.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Fibonacci.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/FibonacciTest.cs) | [Catalog](Home)

## Current implementation

~~~csharp
public static class Fibonacci
{
    public static int CalculateFibonacciNumber(int numberIndex)
    {
        if (numberIndex < 0)
            throw new ArgumentException("Index cannot be negative.", nameof(numberIndex));
        if (numberIndex is 0 or 1)
            return numberIndex;
        return CalculateFibonacciNumber(numberIndex - 1) + CalculateFibonacciNumber(numberIndex - 2);
    }

    public static List<int> GetFibonacciSequence(int maxNumberIndexInclusive)
    {
        List<int> result = new();

        for (int i = 0; i <= maxNumberIndexInclusive; ++i)
            result.Add(CalculateFibonacciNumber(i));

        return result;
    }
}
~~~

## Tests

Run the fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.FibonacciTests."
~~~
