# 009 Less Than 100

Given two numbers, return true if the sum of both numbers is less than 100. Otherwise return false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/009%20Less%20Than%20100.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/009%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program9`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program9
{
    public static bool LessThan100(int a, int b) => a + b < 100;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests9"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(5, 57, true, TestName = "{0} plus {1} is less than hundred")]
[TestCase(77, 30, false, TestName = "{0} plus {1} is not less than hundred")]
[TestCase(0, 59, true, TestName = "{0} plus {1} is less than hundred")]
[TestCase(78, 35, false, TestName = "{0} plus {1} is not less than hundred")]
[TestCase(63, 11, true, TestName = "{0} plus {1} is less than hundred")]
[TestCase(37, 99, false, TestName = "{0} plus {1} is not less than hundred")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Less Than 100?](https://edabit.com/challenge/3ZwEJFANGaSpqnzrs)
Published by [Sover David](https://edabit.com/user/az4cHcNAEbzZwEdpR)

language_fundamentals math validation

Given two numbers, return `true` if the sum of both numbers is less than 100. Otherwise return `false`.

`lessThan100(22, 15) ➞ true`
`// 22 + 15 = 37`

`lessThan100(83, 34) ➞ false`
`// 83 + 34 = 117`

`lessThan100(3, 77) ➞ true`

### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single arithmetic operation (addition) and a comparison operation (`a + b < 100`). These are simple operations that do not depend on the values of `a` and `b`, so the function will always complete in constant time.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameters `a` and `b` and the return value (a boolean). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPsFcOPocntiq2-swCPZpICkrNynjGy5smkeRV1ZL73cgc6rNNzBhStjoI28hI-Wpij7h6FWnny665q8Mk2vGjsc1xBxCGMketAJ9WTg2cS8j_86oCvf-cPy77C7D_TtAwt2nU2h-mX2dfySRDL3bzY=w1018-h911-s-no-gm?authuser=4)

</details>
