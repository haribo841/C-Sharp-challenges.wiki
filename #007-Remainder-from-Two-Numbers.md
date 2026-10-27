# 007 Remainder from Two Numbers

Return the integer remainder when the first number is divided by the second, using C# remainder semantics.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/007%20Remainder%20from%20Two%20Numbers.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/007%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program7`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program7
{
    public static int Remainder(int x, int y) => x % y;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests7"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(7, 2, 1, TestName = "{0} divided by 2 should leave a remainder of {1}")]
[TestCase(3, 4, 3, TestName = "{0} divided by 2 should leave a remainder of {1}")]
[TestCase(-9, 45, -9, TestName = "{0} divided by 2 should leave a remainder of {1}")]
[TestCase(5, 5, 0, TestName = "{0} divided by 2 should leave a remainder of {1}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Return the Remainder from Two Numbers](https://edabit.com/challenge/4p5WBxogs2ENAb4Wu)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

math numbers

There is a single operator in C++, capable of providing the remainder of a division operation. Two numbers are passed as parameters. The first parameter divided by the second parameter will have a remainder, possibly zero. Return that value.

`Remainder(1, 3) ➞ 1`

`Remainder(3, 4) ➞ 3`

`Remainder(-9, 45) ➞ -9`

`Remainder(5, 5) ➞ 0`

The tests only use positive and negative integers.

Don't forget to `return` the result.

### Time Complexity
_O(1)_, which is constant time complexity.

Calculating the remainder using the modulus operator `%` is a single arithmetic operation, and its execution time does not depend on the values of `x` and `y`. Thus, the function will always complete in constant time.

### Space Complexity
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameters `x` and `y`, and the return value (an integer). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOQE2psz0eNzmz-LH1zAmkgeVa1IbRCfHJNswMi0UoHfmV1Dkp5HEhmKjXQZhIkrSrGJThwGFW3em17Hcl_cIhJ4ysd5YjsjbIuru01egDksVvI4qR1QX_WlQLxx9O5Im2IPPH2cyWTsIxWl0bmFEn3=w1560-h782-s-no-gm?authuser=0)

In C# the remainder has the **sign of the dividend**.

</details>
