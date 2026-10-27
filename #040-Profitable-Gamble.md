# 040 Profitable Gamble

Create a function that takes three arguments prob, prize, pay and returns true if prob * prize > pay; otherwise return false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/040%20Profitable%20Gamble.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/040%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program40`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program40
{
    public static bool ProfitableGamble(double prob, int prize, double pay) => prob * prize > pay;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests40"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(0.2, 50, 9, true)]
[TestCase(0.9, 1, 2, false)]
[TestCase(0.9, 3, 2, true)]
[TestCase(0.33, 10, 3.30, true)]
[TestCase(0, 1000, 0.01, false)]
[TestCase(0.1, 1000, 7, true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#033 Profitable Gamble.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Profitable Gamble](https://edabit.com/challenge/ipGXGwbJ3e8aBEu3r)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

conditions math validation

Create a function that takes three arguments `prob`, `prize`, `pay` and returns `true` if `prob * prize > pay`; otherwise return `false`.

To illustrate:

`ProfitableGamble(0.2, 50, 9)`

... should yield `true`, since the net profit is 1 (0.2 * 50 - 9), and 1 > 0.

`ProfitableGamble(0.2, 50, 9) ➞ true`

`ProfitableGamble(0.9, 1, 2) ➞ false`

`ProfitableGamble(0.9, 3, 2) ➞ true`

A profitable gamble is a game that yields a positive net profit, where net profit is calculated in the following manner: net_outcome = probability_of_winning * prize - cost_of_playing.

### Time Complexity:
The time complexity of `profitableGamble` is _O(1)_. The function performs a fixed number of operations (one multiplication and one comparison) regardless of the input values.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`prob`, `prize`, and `pay`) and the return value (a boolean). No additional memory is allocated that scales with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOV5I-IygM86AB468qRan-j89okTBZgWcEuIOKQl-E8yVHMbf3sdBW5L59pac2jbPBKBd0t_r_wxvx4GJUODkHct1Kj_xublfTZl4wMoWoAkkINi9WTc0DJX4VKRKLrv9dW4rQv2BJG_B3io5hq6Piw=w426-h911-s-no-gm?authuser=0)

</details>
