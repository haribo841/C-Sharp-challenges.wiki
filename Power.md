# Power

An educational integer-power implementation. The base and exponent must be nonnegative. The zero-exponent result is one, and the method multiplies iteratively for positive exponents. Values use the int range.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Power.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/PowerTest.cs) | [Catalog](Home)

## Current implementation

~~~csharp
public static class Power
{
    public static int DoPower(int a, int b)
    {
        if (a < 0) throw new ArgumentOutOfRangeException(nameof(a));
        if (b < 0) throw new ArgumentOutOfRangeException(nameof(b));
        int result = 1;
        for (int i = 0; i < b; i++)
            result *= a;
        return result;
    }
}
~~~

## Tests

Run the fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test."
~~~
