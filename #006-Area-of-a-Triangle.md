# 006 Area of a Triangle

Write a function that takes the base and height of a triangle and return its area.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/006%20Area%20of%20a%20Triangle.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/006%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program6`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program6
{
    public static int TriArea(int b, int h) => b * h / 2;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests6"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(3, 2, 3, TestName = "base {0} with height 60 should give an area of {1}")]
[TestCase(5, 4, 10, TestName = "base {0} with height 60 should give an area of {1}")]
[TestCase(10, 10, 50, TestName = "base {0} with height 60 should give an area of {1}")]
[TestCase(0, 60, 0, TestName = "base {0} with height 60 should give an area of {1}")]
[TestCase(12, 11, 66, TestName = "base {0} with height 60 should give an area of {1}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Area of a Triangle](https://edabit.com/challenge/aiaLK9Tg6qc8sLDjv)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

geometry math numbers

Write a function that takes the base and height of a triangle and `return` its area.

`triArea(3, 2) ➞ 3`

`triArea(7, 4) ➞ 14`

`triArea(10, 10) ➞ 50`

Notes

* The area of a triangle is: `(base * height) / 2`

* Don't forget to return the result.

### Time Complexity
_O(1)_, which is constant time complexity.

The function performs a few basic arithmetic operations (multiplication and division) and returns the result.
The time taken for this operation does not depend on the size or value of the input; it is constant.

### Space Complexity
_O(1)_, which is constant space complexity.

The function uses a fixed amount of space for the input parameters `base` and `height`, and the return value.
No additional memory is allocated dynamically.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOplYwH8Oa3pK3ocPPVZGOi7Xn7KLB0NUaWmJuQuU9bLgqq9ZSIulU238S1NwOH2p9WNjrn5RvKq2Vifx_rZW46R2tsZMMvt7xhtuOcG10PmsUddi7Rud41w7koCTI7alQsobHA7FLR6Xof8et_3T5H=w1493-h911-s-no-gm?authuser=4)

In C#, `>>` on int is an _arithmetic right shift_. For negative numbers it rounds toward negative infinity, not toward zero.

The bitwise right shift approach is faster than the arithmetic division for dividing by 2 when inputs are guaranteed to be non-negative. However, remember that bitwise shifts can give incorrect results if the product of base * height is negative, as it doesn't handle rounding in the same way.

</details>
