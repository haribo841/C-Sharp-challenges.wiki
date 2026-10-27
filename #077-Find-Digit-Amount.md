# 077 Find Digit Amount

Create a function that takes a number as an argument and returns the amount of digits it has.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/077%20Find%20Digit%20Amount.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/077%20Test.cs) | [Catalog](Home)

## Approach

Repeatedly divide the signed integer by ten, counting at least one digit. This also handles zero, negative values and int.MinValue without overflowing through an absolute-value operation.

## Current implementation

The excerpt below is from `Program77`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program77
{
    public static int FindDigitAmount(int num)
    {
        int digits = 0;
        do
        {
            digits++;
            num /= 10;
        }
        while (num != 0);

        return digits;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests77"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 1)]
[TestCase(67, 2)]
[TestCase(123, 3)]
[TestCase(55551, 5)]
[TestCase(96456431, 8)]
[TestCase(0, 1)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
