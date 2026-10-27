# 154 Equality of 3 Values

Create a function that takes three integer arguments (a, b, c) and returns the amount of integers which are of equal value.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/154%20Equality%20of%203%20Values.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/154%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program154`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program154
{
    public static int Equal(int a, int b, int c)
    {
        var arr = new int[] { a, b, c };
        int distinctCount = arr.Distinct().Count();

        if (distinctCount == arr.Length)
            return 0;
        else
            return arr.Length - (distinctCount - 1);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests154"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2, 3, 4, 0)]
[TestCase(7, 3, 7, 2)]
[TestCase(4, 4, 4, 3)]
[TestCase(7, 3, 4, 0)]
[TestCase(3, 3, 6, 2)]
[TestCase(1, 1, 1, 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
