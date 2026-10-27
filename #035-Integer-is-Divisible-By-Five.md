# 035 Integer is Divisible By Five

Create a function that returns true if an integer is evenly divisible by 5, and false otherwise.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/035%20Integer%20is%20Divisible%20By%20Five.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/035%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program35`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program35
{
    public static bool DivisibleByFive(int n) => n % 5 == 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests35"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(7, false, TestName = "{0} is not divisible by 5")]
[TestCase(5, true, TestName = "{0} is evenly divisible by 5")]
[TestCase(15, true, TestName = "{0} is evenly divisible by 5")]
[TestCase(33, false, TestName = "{0} is not divisible by 5")]
[TestCase(-18, false, TestName = "{0} is not divisible by 5")]
[TestCase(999, false, TestName = "{0} is not divisible by 5")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#028 Integer is Divisible By Five.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Check if an Integer is Divisible By Five](https://edabit.com/challenge/TreSPhQnP8ta8kFFT)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

math numbers validation

Create a function that returns `true` if an integer is evenly divisible by 5, and `false` otherwise.

`divisibleByFive(5) ➞ true`

`divisibleByFive(-55) ➞ true`

`divisibleByFive(37) ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `divisibleByFive` is _O(1)_, or constant time. The function performs a single modulus operation (`num % 5`), which completes in constant time, regardless of the value of `num`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`num`) and the return value (a boolean). There is no additional memory allocation that scales with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczO58f_GQJUN2btbCDrl4hN3sjg0b4-3ToW0ZvEoVM4fhly9NuKMuzf0meYBPQFXtPbq-J7-BH9__QrO6eYo4MA9LYDlrNT0K3GsOdkDHgge9ORlNw49z4PqVkr6TuIcHyZHH4hfMlOZjA9Kj3lCiT-1=w556-h911-s-no-gm?authuser=0)

</details>
