# 017 Using the AND Operator

Consider a && b: a is checked if it is true or false. If a is false, false is returned. b is checked if it is true or false. If b is false, false is returned. Otherwise, true is returned (as both a and b are therefore true ). Rembember that the default value for bool is false. (eg. var c = new bool(); c is false.) The && operator will only return true for true && true. Make a function using the && operator.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/017%20Using%20the%20AND%20Operator.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/017%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program17`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program17
{
    public static bool And(bool x, bool y) => x && y;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests17"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(true, true, true, TestName = "{0} AND {1} is equal to {2}")]
[TestCase(true, false, false, TestName = "{0} AND {1} is equal to {2}")]
[TestCase(false, true, false, TestName = "{0} AND {1} is equal to {2}")]
[TestCase(false, false, false, TestName = "{0} AND {1} is equal to {2}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Using the "&&" Operator](https://edabit.com/challenge/huxpwewKXKxWWdcsr)
Published by [Bjarte](https://edabit.com/user/LLMLqdu88FJrqPENo)

language_fundamentals logic validation

C# has a logical operator `&&`. The `&&` operator takes two boolean values, and returns `true` if both values are `true`.

Consider `a && b`:

* `a` is checked if it is `true` or `false`.
* If `a` is `false`, `false` is returned.
* `b` is checked if it is `true` or `false`.
* If `b` is `false`, `false` is returned.
* Otherwise, `true` is returned (as both `a` and `b` are therefore `true` ).
* Rembember that the default value for bool is `false`. (eg. `var c = new bool();` `c` is `false`.)

The `&&` operator will only return `true` for `true && true`.

Make a function using the `&&` operator.

`And(true, false) ➞ false`

`And(true, true) ➞ true`

`And(false, true) ➞ false`

`And(false, false) ➞ false`

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPQfqhCjTNDkboUAkOfrthuP3AGlL7IPjO3a1hLJ8vYhoFYrStQJqPnsEr9CcI2NW8c8tPaJ-wh5l6u9Tbt1drezYyLM4TRpZR_pwQ7SMoXKnHK6H8hgZe7O376v3P_V-Jn7AxSAxXU0DYNRSSBu79Y=w1600-h846-s-no-gm?authuser=4)

### Time Complexity:
The time complexity of andAnd is _O(1)_, or constant time. Checking the values of `x` and `y` with the `&&` operator is a single operation that does not depend on any input size. Short-circuit evaluation (skipping `y` if `x` is `false`) does not change the time complexity because it remains a single operation.

### Space Complexity:
The space complexity is also _O(1)_.  The function only requires space to store the input parameters `x` and `y` and the return value (a boolean). No additional space is required that varies with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPp5fIRnZ4hTunhHGgf5QSmcoUTA7IyR--IBvnJv5b4S4HOmLJHf5cnI-1HcQJSRRUXh-qxOJ83prAJB2Ny_BdYfvtGA4fkcbrGzB_j-5luL_aMhTQK0hZhBMEeD7_TU5Ow_prDhzo9lAdhC7Yayivl=w1560-h825-s-no-gm?authuser=4)

</details>
