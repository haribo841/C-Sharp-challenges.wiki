# 001 Sum of Two Numbers

Create a function that takes two numbers as arguments and returns their sum.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/001%20Sum%20of%20Two%20Numbers.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/001%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program1`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program1
{
    public static int Sum(int a, int b) => a + b;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests1"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2, 3, 5, TestName = "{0} plus {1} should be {2}")]
[TestCase(-3, -6, -9, TestName = "{0} plus {1} should be {2}")]
[TestCase(7, 3, 10, TestName = "{0} plus {1} should be {2}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Return the Sum of Two Numbers](https://edabit.com/challenge/xfRucdwGksiyjZq4K)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

algebra language_fundamentals math numbers

Create a function that takes two numbers as arguments and returns their sum.

`addition(3, 2) ➞ 5`

`addition(-3, -6) ➞ -9`

`addition(7, 3) ➞ 10`

Notes
Don't forget to `return` the result.

### Time Complexity
The time complexity of this function is _O(1)_, which is constant time complexity.
Adding two integers is a single operation that doesn’t depend on the size of the inputs. The function will always execute in constant time regardless of the values of `a` and `b`.

### Space Complexity
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires a small, fixed amount of space to store the input parameters and the return value (an integer). It doesn’t use any additional space that scales with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNVieXLZLbgtFaUoOvyceMHY8-F4NEs3G2fcppVgTmtkT-3FqfLT3ZX4w6Xj2o2D-n25ArYp-zxXsOZqFm9CWArvXl7vikFQ8UExplHHhGtr_u8FggLla9V1scNUUNVewczHrktzH3Taf5sRODOWadZ=w1493-h911-s-no-gm?authuser=4)

There is no meaningful runtime difference between the expression-bodied method and the block-bodied one; the operation itself (`+`) dominates and will be inlined.

C# arithmetic is unchecked by default unless your project enables checked arithmetic. To catch overflow at runtime use `checked`.

</details>
