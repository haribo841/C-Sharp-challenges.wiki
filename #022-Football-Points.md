# 022 Football Points

Create a function that takes the number of wins, draws and losses and calculates the number of points a football team has obtained so far.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/022%20Football%20Points.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/022%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program22`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program22
{
#pragma warning disable IDE0060 // Remove unused parameter
    public static int FootballPoints(int wins, int draws, int losses) => wins * 3 + draws;
#pragma warning restore IDE0060 // Remove unused parameter
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests22"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 2, 3, 5, TestName = "{0} wins and {1} draws makes {3} points")]
[TestCase(5, 5, 5, 20, TestName = "{0} wins and {1} draws makes {3} points")]
[TestCase(1, 0, 0, 3, TestName = "{0} wins and {1} draws makes {3} points")]
[TestCase(0, 7, 0, 7, TestName = "{0} wins and {1} draws makes {3} points")]
[TestCase(0, 0, 15, 0, TestName = "{0} wins and {1} draws makes {3} points")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Football Points](https://edabit.com/challenge/R8hKBE5wcNivmtPQ7)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algebra math numbers

Create a function that takes the number of `wins`, `draws` and `losses` and calculates the number of points a football team has obtained so far.
* `wins` get 3 points
* `draws` get 1 point
* `losses` get 0 points

`FootballPoints(3, 4, 2) ➞ 13`

`FootballPoints(5, 0, 2) ➞ 15`

`FootballPoints(0, 0, 1) ➞ 0`

Inputs will be numbers greater than or equal to `0`.

### Time Complexity:
The time complexity of `FootballPoints` is _O(1)_. The function performs a constant number of operations regardless of the input values.

### Space Complexity:
The space complexity is also _O(1)_. No additional data structures or memory are used beyond the local computation.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMIiFnB9tmpIadlx2RP4fv7qO756zDWZJcBWeRJtHJi8-liQjZeXk9xUv7eBsdAEDZ-ibsXHQ6uyEUiaAO3TBDu9hFahuXovLPkNxxQ2TQU5xesYGlK-9QJFt1g9oSyh9Jgkw1LGKSjWqTOzkfW_YrL=w1560-h782-s-no-gm?authuser=4)

</details>
