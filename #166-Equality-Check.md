# 166 Equality Check

In this challenge, you must verify the equality of two different values given the parameters a and b. Both the value and type of the parameters need to be equal. The possible types of the given parameters are: Numbers Strings Booleans (false or true) What have you learned so far that will permit you to do two different checks (value and type) with a single statement? Implement a function that returns true if the parameters are equal, and false if they are not.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/2%20Medium/166%20Equality%20Check.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/2%20Medium/166%20Test.cs) | [Catalog](Home)

## Approach

Require the same runtime type and equal value. The tests distinguish an integer from a floating-point value and from a string, and cover null explicitly.

## Current implementation

The excerpt below is from `Program166`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program166
{
    public static bool CheckEquality(object? a, object? b)
    {
        return a?.GetType() == b?.GetType() && Equals(a, b);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests166"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 1, true)]
[TestCase(1, 1.0, false)]
[TestCase(0, false, false)]
[TestCase("1", 1, false)]
[TestCase("same", "same", true)]
[TestCase("same", "Same", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
