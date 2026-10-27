# 041 Multiple of 100

Create a function that takes an integer and returns true if it's divisible by 100, otherwise return false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/041%20Multiple%20of%20100.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/041%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program41`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program41
{
    public static bool Divisible(int number) => number % 100 == 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests41"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, false)]
[TestCase(100, true)]
[TestCase(1000, true)]
[TestCase(111000, true)]
[TestCase(-1, false)]
[TestCase(0, true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#034 Multiple of 100.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Multiple of 100](https://edabit.com/challenge/66qdAQ97ensseygrk)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

algebra conditions math validation

Create a function that takes an integer and returns `true` if it's divisible by 100, otherwise return `false`.

`Divisible(1) ➞ false`

`Divisible(1000) ➞ true`

`Divisible(100) ➞ true`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `divisibleByHundred` is _O(1)_, or constant time. The function performs a single modulus operation and comparison, which complete in constant time regardless of the input value.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`number`) and the return value (a boolean). No additional memory is allocated that scales with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNLY2EYCk8uwKsWiMO5uzxhjvalEdJuBUB2DbJLIXDJxvuEcnpOc8FceIZA1NvR_LRsVcC2c8KFpBUb6sGbkRPQpPelXZc0dkv04Am6FhU5QjobrwBTOMuSEpBjzFD-t4vY3ATG2a4XNs_MEfaMu24p=w506-h911-s-no-gm?authuser=0)

</details>
