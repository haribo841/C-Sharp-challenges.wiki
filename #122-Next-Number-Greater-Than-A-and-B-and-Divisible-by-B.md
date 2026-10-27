# 122 Next Number Greater Than A and B and Divisible by B

You are given two numbers a and b. Create a function that returns the next number greater than a and b and divisible by b.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/122%20Next%20Number%20Greater%20Than%20A%20and%20B%20and%20Divisible%20by%20B.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/122%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program122`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program122
{
    public static int DivisibleByB(int a, int b)
    {
        int c = b;
        while (c <= a || c % b != 0)
        {
            c += b;
        }
        return c;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests122"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(17, 8, 24)]
[TestCase(98, 3, 99)]
[TestCase(14, 11, 22)]
[TestCase(11, 8, 16)]
[TestCase(450, 36, 468)]
[TestCase(1019, 13, 1027)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
