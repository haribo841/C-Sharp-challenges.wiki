# 015 Word without First Character

Create a function that takes a word and returns the new word without including the first character.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/015%20Word%20without%20First%20Character.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/015%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program15`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program15
{
    public static string NewWord(string str) => str[1..];
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests15"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("pokhara", "okhara", TestName = "{0} is not equal to {1}")]
[TestCase("biratnagar", "iratnagar", TestName = "{0} is equal to {1}")]
[TestCase("nepal", "epal", TestName = "{0} is not equal to {1}")]
[TestCase("damak", "amak", TestName = "{0} is not equal to {1}")]
[TestCase("itahari", "tahari", TestName = "{0} is equal to {1}")]
[TestCase("rasuwa", "asuwa", TestName = "{0} is equal to {1}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Word without First Character](https://edabit.com/challenge/TSnCTC6QiW4m5wCjj)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

formatting language_fundamentals strings noC#substitute

Create a function that takes a word and returns the new word without including the first character.

`newWord("apple") ➞ "pple"`

`newWord("cherry") ➞ "herry"`

`newWord("plum") ➞ "lum"`

The input is always a valid word.

### Time Complexity:
The time complexity of the `NewWord` function is  _O(n)_.
Substring must copy the _n−1_ characters into a new string, so runtime grows linearly with the input length.

### Space Complexity:
The space complexity is also _O(n)_.
A new string of length _n−1_ is allocated (roughly _(n−1)×2_ bytes for UTF-16 chars plus the string object overhead), so extra memory usage is linear in the input length.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMfi0LfQTkwX3FKHsXSUPEx6etXJNazH5KQvWJNNgGPOG4kGh9luJXT_mY_KFYpjz-zV7PXHdYx2r3H8rdXBny-wmnlFK6RTW2-LSQtCAYS7AfTqmg7LlCRG0oF918PUUC3dAjNHE7Oovwz84H3YbKC=w489-h911-s-no-gm?authuser=0)


Method | Mean time (approx.) | Allocations | Bytes allocated | Relative performance | Notes
-- | -- | -- | -- | -- | --
Substring(1) | ~5 ns | 1 | 32–40 B | Fastest (rank 1) | Clear intent, optimal for this task
Range slice str[1..] | ~5 ns | 1 | 32–40 B | Fastest (rank 1) | Same performance as Substring
new string(str.AsSpan(1)) | ~6–7 ns | 1 | 32–40 B | Slightly slower | Extra span handling overhead
Skip(1).ToArray() | ~55–110 ns | 2 | 152–288 B | Slowest by far | LINQ iterator + extra copy/allocation

</details>


