# 172 Length of Number

Create a function that takes a number n and returns its length.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/172%20Length%20of%20Number.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/172%20Test.cs) | [Catalog](Home)

## Approach

Keep this original challenge as a separate catalog entry, while reusing Program77's signed-safe digit-count implementation.

## Current implementation

The excerpt below is from `Program172`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program172
{
    public static int Length(int n) => Program77.FindDigitAmount(n);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests172"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(12, 2)]
[TestCase(6000, 4)]
[TestCase(314, 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#059 Length of Number.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Length of Number](https://edabit.com/challenge/52GYrbMJsMk3BrCeu)
Published by [Someone1](https://edabit.com/user/bi7cvQ3sziZHxhXJa)

numbers

Create a function that takes a number n and returns its length.

`Length(10) ➞ 2`

`Length(5000) ➞ 4`

`Length(0) ➞ 1`

To calculate the length of a number 𝑛, the function might involve either:

1. **Conversion to a string** and measuring the length of the string.

2. **Mathematical calculation**, e.g., repeatedly dividing by 10 to count the number of digits.

### Time Complexity:
**Approach 1: Using String Conversion**
1. **String conversion** (`n.ToString()`): The time complexity of converting an integer to a string is _O(log n)_, where 𝑛 is the input number. This is because the number of digits in 𝑛 determines the number of iterations required to process each digit.
2. **Length retrieval**: Retrieving the length of a string is _O(1)_.

**Approach 2: Mathematical Calculation**
1. **Division by 10**: The while loop runs ⌊log<sub>10</sub>(𝑛)⌋+1 times, as each division reduces 𝑛 by a factor of 10. Overall Time Complexity is _O(log n)_.

**Approach 3: Using Logarithms**
1. **Logarithm Calculation**: Calculating the base-10 logarithm of 𝑛 (`Math.Log10`) is a constant-time operation, as the logarithm is computed directly via hardware or optimized libraries.
2. **Flooring and Adding**: These are basic arithmetic operations, which are also _O(1)_.

### Space Complexity:
**Approach 1: Using String Conversion**
1. **String allocation**: Converting 𝑛 to a string requires _O(log n)_ space to store the string representation of the number.
2. **Additional variables**: Constant space, _O(1)_.

**Approach 2: Mathematical Calculation**
1. **Additional variables**: Only constant space is used for the loop counter and intermediate calculations, so _O(1)_.

**Approach 3: Using Logarithms**
1. **Space for Variables**: Constant space is used for storing the absolute value of 𝑛, intermediate results, and the final result.
2. **No Additional Storage**: Unlike string-based approaches, this does not allocate any extra memory for storing strings or iterating through digits.

Approach 1![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:WY9SWc5l)

Approach 2![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:rWQweVd3)

Approach 3![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:usPAeUcA)

//Create a function that takes a number n and returns its length.

</details>
