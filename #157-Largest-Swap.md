# 157 Largest Swap

Create a function that takes a two-digit number and determines if it's the largest of two possible digit swaps.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/157%20Largest%20Swap.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/157%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program157`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program157
{
    public static bool LargestSwap(int num)
    {
        int reverse = 0;
        int originalNum = num;

        while (num != 0)
        {
            int rem = num % 10;
            reverse = reverse * 10 + rem;
            num /= 10;
        }

        return originalNum >= reverse;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests157"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(27, false)]
[TestCase(43, true)]
[TestCase(14, false)]
[TestCase(53, true)]
[TestCase(99, true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
