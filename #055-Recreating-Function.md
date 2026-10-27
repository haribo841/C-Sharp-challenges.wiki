# 055 Recreating Function

The Math.Abs() function returns the absolute value of a number. This means that it returns a number's positive value. You can think of it as the distance away from zero. Create a function that recreates this functionality.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/055%20Recreating%20Function.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/055%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program55`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program55
{
    public static int Absolute(int num) => (num ^ (num >> 31)) - (num >> 31);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests55"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(-5, 5)]
[TestCase(-3, 3)]
[TestCase(250, 250)]
[TestCase(0, 0)]
[TestCase(6, 6)]
[TestCase(1103, 1103)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#049 Recreating Function.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Recreating the abs() Function](https://edabit.com/challenge/nK57J5MtLWgGtecPx)
Published by [Werdna](https://edabit.com/user/buX4mCQhtXCfBjeno)

language_fundamentals math numbers

The `Math.Abs()` function returns the absolute value of a number. This means that it returns a number's positive value. You can think of it as the distance away from zero.

Create a function that recreates this functionality.

`absolute(-3) ➞ 3`

`absolute(250) ➞ 250`

Tests will only include valid numbers.

Don't use the `Math.Abs()` function (it will defeat the purpose of the challenge).

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a constant number of operations (comparison and conditional return).

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for the parameter `num` and the return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczM4w5N6tXg9H3NZglQAYWs8k42mVGwS0FFb9sxXpjMTvjQ_8t-JGGoyjcdkeZa8q2O55ZM20kJ8Ev4GV_5iLFi8Y6s_EowaumCfIp3sMMd9HxIp8wA3VxvzaMUnH8HJ47jdb4nsOAef4ICuMiUyCQj7=w344-h911-s-no-gm?authuser=0)

</details>
