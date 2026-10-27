# 010 Are the Numbers Equal

Create a function that takes two integers and checks if they are equal.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/010%20Are%20the%20Numbers%20Equal.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/010%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program10`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program10
{
    public static bool IsEqual(int num1, int num2) => num1 == num2;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests10"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2, 2, true, TestName = "{0} is equal to {1}")]
[TestCase(88, 88, true, TestName = "{0} is equal to {1}")]
[TestCase(36, 35, false, TestName = "{0} is not equal to {1}")]
[TestCase(1, 1, true, TestName = "{0} is equal to {1}")]
[TestCase(5, 6, false, TestName = "{0} is not equal to {1}")]
[TestCase(4, 8, false, TestName = "{0} is not equal to {1}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Are the Numbers Equal?](https://edabit.com/challenge/oDnoAHEnAsL78sQh9)
Published by [JJCUBER](https://edabit.com/user/eEyuiHGDmjdMbfwPp)

conditions language_fundamentals logic

Create a function that takes two integers and checks if they are equal.

`IsEqual(5, 6) ➞ false`

`IsEqual(1, 1) ➞ true`

`IsEqual(36, 35) ➞ false`

### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single comparison operation (`num1 == num2`), which does not depend on the values of `num1` and `num2`. Thus, it will always complete in constant time.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameters `num1` and `num2`, as well as the return value (a boolean). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMKKldKZeC7EsuC0j4buD9g0UCka_8Uhpg73Hogz7LJLoG-3kH-5qZD30dtof2TVYzvKGb1G30mDtpdDK5AR8ch64hYxZdzVPmLiVYspFzakwHjzl_rWzvQ8-BrWHJheNqEtHcdXFiNTg66xlY1th-y=w1274-h911-s-no-gm?authuser=4)

</details>
