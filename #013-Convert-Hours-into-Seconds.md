# 013 Hours into Seconds

Write a function that converts hours into seconds.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/013%20Hours%20into%20Seconds.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/013%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program13`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program13
{
    public static int HowManySeconds(int hours) => hours * 3600;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests13"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2, 7200, TestName = "{0} hours are equal to {1} seconds")]
[TestCase(10, 36000, TestName = "{0} hours are equal to {1} seconds")]
[TestCase(24, 86400, TestName = "{0} hours are equal to {1} seconds")]
[TestCase(36, 129600, TestName = "{0} hours are equal to {1} seconds")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Convert Hours into Seconds](https://edabit.com/challenge/CtzPuYwxvZwkqxLda)
Published by [superturtle2010](https://edabit.com/user/xW7dMKo9tMju27Gir)

language_fundamentals math numbers

Write a function that converts hours into seconds.

`howManySeconds(2) ➞ 7200`

`howManySeconds(10) ➞ 36000`

`howManySeconds(24) ➞ 86400`

60 seconds in a minute, 60 minutes in an hour

Don't forget to return the result.

### Time Complexity:
The time complexity of the howManySeconds function is  _O(1)_.
Multiplying `hours` by 3600 is a single arithmetic operation that does not depend on the size of the input. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameter `hours` and the return value (an integer). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczO1KThsxAh65_zL8WMrGKvQGpA5pfmeM_3RmM1tZ-UmdRbX8-X43zz-Yoo_uHldks6tg2pWELy0YgY8Lk8WjyL9tXbWcsxElHAx1-OnBpThZmvbIsx7jXN_nws7sIprABqwJZyJA3FSi1IvNsBZR5A5=w1560-h782-s-no-gm?authuser=4)

As with many int operations if `hours` is outside the range `[-596523, 596523]` the multiplication will overflow a 32-bit int (in an unchecked context it will wrap).
* Computed bounds: `int.MaxValue / 3600 = 596523` and `ceil(int.MinValue / 3600) = -596523`.
* So only `hours` ∈ `[-596523, 596523]` are guaranteed to produce a correct, non-overflowing `int` result.

</details>
