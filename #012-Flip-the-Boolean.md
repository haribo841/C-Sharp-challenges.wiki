# 012 Flip the Boolean

Create a function that reverses a boolean value.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/012%20Flip%20the%20Boolean.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/012%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program12`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program12
{
    public static bool Reverse(bool boolean) => !boolean;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests12"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(false, true)]
[TestCase(true, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Flip the Boolean](https://edabit.com/challenge/seB6cQjuSqgudatyF)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

conditions language_fundamentals logic

Create a function that reverses a boolean value.

`Reverse(true) ➞ false`

`Reverse(false) ➞ true`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of the reverse function is  _O(1)_.
Negating a boolean value with the `!` operator is a single operation that does not depend on the input size. Thus, it will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameter boolean and the return value (a boolean). No additional space is required that would vary with the input size.
![flowchart](https://lh3.googleusercontent.com/pw/AP1GczN24TDBgqTtZhcwYB2LA0m7zrktW89rYVnqhBM1p_SKPyzq_Ysccpxk6IsSfDCdODhQ2hpFRnA6rB608P6-YXY9kmV6Fs-8Sbv4R_7kkyp9_-50J0FBRumznEHMHj3OZCL7SzfhUj4xA0ZrEMmXj6s4=w1600-h802-s-no-gm?authuser=4)

</details>
