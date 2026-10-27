# 036 Correct the Mistakes

Look at the examples below to get an idea of what the function should do.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/036%20Correct%20the%20Mistakes.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/036%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program36`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program36
{
    public static int Squaed(int b)
    {
        return b * b;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests36"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(10, 100)]
[TestCase(69, 4761)]
[TestCase(666, 443556)]
[TestCase(-21, 441)]
[TestCase(21, 441)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#029 Correct the Mistakes.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Correct the Mistakes](https://edabit.com/challenge/dWoZAR2iXWqn8ieCa)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algebra bugs language_fundamentals

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`Squared(5) ➞ 25`

`Squared(9) ➞ 81`

`Squared(100) ➞ 10000`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity of `squared` is _O(1)_, or constant time. The function performs a single multiplication operation, which completes in constant time regardless of the value of `b`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`b`) and the return value (an integer). No additional memory allocation is required that scales with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMqAYTJv5j7tBah6mHYO-iSzgRuBEU0LFufybrjo1PoUGUF1Z0dt21UDM_dX2-IV2QUsmd4jwiDelFmGkwPTU3eT553n8FKoHl5Ebyho5KAmodbSJMAVeCCuVvzh5xE3_eDD5tM2gD7ZXCa_FXXQ0s4=w395-h911-s-no-gm?authuser=0)

</details>
