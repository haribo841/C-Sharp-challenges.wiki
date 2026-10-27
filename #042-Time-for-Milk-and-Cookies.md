# 042 Time for Milk and Cookies

Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa! Create a function that accepts year, month and day as integers and returns true if it's Christmas Eve (December 24th) and false otherwise.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/042%20Time%20for%20Milk%20and%20Cookies.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/042%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program42`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program42
{
#pragma warning disable IDE0060 // Remove unused parameter
    public static bool TimeForMilkAndCookies(int year, int month, int day) => month == 12 && day == 24;
#pragma warning restore IDE0060 // Remove unused parameter
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests42"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2013, 12, 24, true)]
[TestCase(2013, 0, 23, false)]
[TestCase(3000, 12, 24, true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#035 Time for Milk and Cookies.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Is it Time for Milk and Cookies?](https://edabit.com/challenge/BZYLkZCACxhm5JX4b)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

dates validation

Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa! Create a function that accepts a year, month and day as integers and returns `true` if it's Christmas Eve (December 24th) and `false` otherwise.

`Date(2013, 12, 24) ➞ true`

`Date(2013, 0, 23) ➞ false`

`Date(3000, 12, 24) ➞ true`

### Time Complexity:
The time complexity of `TimeForMilkAndCookies` is _O(1)_, or constant time. It performs two comparisons (`month == 12` and `day == 24`), which execute in constant time, regardless of the input values.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires memory for the input parameters (`year`, `month`, `day`) and the return value (a boolean). There is no additional memory usage that scales with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMqa_5g8rtZr1nJPt68mVCg-ldozBvJOXA3QWYyFdUv9AGS5IAkG5f6aiAin7mUO36bqfxW4W8Hr2ii58zMkl7GOIDQendvYBZ__-MlUA45Up7yD4-FQF5ZLhlZo8Y9s6b6j-O2bpxc3a8ycRNFgLEg=w471-h911-s-no-gm?authuser=0)

</details>
