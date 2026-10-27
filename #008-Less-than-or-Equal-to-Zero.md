# 008 Less than or Equal to Zero

Create a function that takes a number as its only argument and returns true if it's less than or equal to zero, otherwise return false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/008%20Less%20than%20or%20Equal%20to%20Zero.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/008%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program8`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program8
{
    public static bool LessThanOrEqualToZero(double a) => a <= 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests8"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(5, false)]
[TestCase(0, true)]
[TestCase(-5, true)]
[TestCase(1, false)]
[TestCase(2, false)]
[TestCase(1000, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Is the Number Less than or Equal to Zero?](https://edabit.com/challenge/7KFAJSSp3pmE8bHhK)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

conditions language_fundamentals validation

Create a function that takes a number as its only argument and returns `true` if it's less than or equal to zero, otherwise return `false`.

`lessThanOrEqualToZero(5) ➞ false`

`lessThanOrEqualToZero(0) ➞ true`

`lessThanOrEqualToZero(-2) ➞ true`

Don't forget to `return` the result.


### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single comparison operation (`a <= 0`), which does not depend on the value of `a`. Thus, it will always complete in constant time.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameter `a` and the return value (a boolean). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMO3VNb4kKISfJCCmoCQs_3aN-aqAjGpNNFKLzJFnZj8cYvp89B79AG0he5smuea70M__N9K2yFNQHIkQ0qLhO1elF7bdUgNhFbFu6orGgd_CIy0MJx_iviOvUMHn5QsPJNgAZeL6y0azIV2ZJoZc92=w1466-h911-s-no-gm?authuser=4)

Important edge cases (behavior you should be aware of):

* `double.NaN <= 0` is **false**, so the function returns `false` for `NaN`.

* `double.NegativeInfinity <= 0` is **true**; `double.PositiveInfinity <= 0` is **false**.

* `-0.0 <= 0` is **true** (IEEE-754 semantics treat `-0.0 == 0.0`).

</details>
