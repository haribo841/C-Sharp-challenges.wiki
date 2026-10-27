# 021 The Farm Problem

In this challenge, a farmer is asking you to tell him how many legs can be counted among all his animals. The farmer breeds three species: chickens = 2 legs cows = 4 legs pigs = 4 legs The farmer has counted his animals and he gives you a subtotal for each species. You have to implement a function that returns the total number of legs of all the animals.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/021%20The%20Farm%20Problem.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/021%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program21`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program21
{
    public static int Animals(int chickens, int cows, int pigs) => 2 * chickens + 4 * (cows + pigs);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests21"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(5, 2, 8, 50, TestName = "{0} chickens, {1} cows and {2} pigs have {3} legs together")]
[TestCase(3, 4, 7, 50, TestName = "{0} chickens, {1} cows and {2} pigs have {3} legs together")]
[TestCase(1, 2, 3, 22, TestName = "{0} chickens, {1} cows and {2} pigs have {3} legs together")]
[TestCase(3, 5, 2, 34, TestName = "{0} chickens, {1} cows and {2} pigs have {3} legs together")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [The Farm Problem](https://edabit.com/challenge/4AaTbg5NuA8eSijcr)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

algorithms language_fundamentals math

In this challenge, a farmer is asking you to tell him how many legs can be counted among all his animals. The farmer breeds three species:

* `chickens` = 2 legs
* `cows` = 4 legs
* `pigs` = 4 legs

The farmer has counted his animals and he gives you a subtotal for each species. You have to implement a function that returns the **total number of legs** of all the animals.

`animals(2, 3, 5) ➞ 36`

`animals(1, 2, 3) ➞ 22`

`animals(5, 2, 8) ➞ 50`

Don't forget to `return` the result.

The order of animals passed is `animals(chickens, cows, pigs)`.

Remember that the farmer wants to know the total number of legs and not the total number of animals.

### Time Complexity:
The time complexity of `animals` is _O(1)_, or constant time. The function performs a fixed number of operations: three multiplications and two additions, all of which are independent of the size of the input values. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters (`chickens`, `cows`, and `pigs`) and the return value (an integer). No additional space is required that varies with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPIjTIvZ3yqF06QTuJ_OOqbKlrF3BqG68KcKQ-qGYxQkm-Wo3WHHCoQX1IonYD4iAMzjXmr2F1VS_kK6NdZBMRnhLGlZW-4URX25MU7H7vn1fhE3spV5TIQKqpgpU4CQ65b4vPo7_GuWg7H9Dc7SPXr=w1600-h802-s-no-gm?authuser=4)


Implementation | Relative speed | Notes
-- | -- | --
Animals_Mul | Fastest (tie) | Simple arithmetic, JIT optimizes fully
Animals_Grouped | Fastest (tie) | Same generated machine code as Mul
Animals_Expanded | Fastest (tie) | Often optimized to zero-cost by JIT
Animals_Shift | Fastest (tie) | No advantage over multiplication
Animals_Checked | Slowest | Extra overflow checks prevent full optimization

</details>
