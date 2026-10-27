# 052 String Odd or Even

Given a string, return true if its length is even or false if the length is odd.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/052%20String%20Odd%20or%20Even.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/052%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program52`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program52
{
    public static bool OddOrEven(string word) => word.Length % 2 == 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests52"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("apples", true)]
[TestCase("banana", true)]
[TestCase("cherry", true)]
[TestCase("mango", false)]
[TestCase("peach", false)]
[TestCase("pears", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#046 String Odd or Even.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Is the String Odd or Even?](https://edabit.com/challenge/MtBza9fC7LJ3SzQee)
Published by [superturtle2010](https://edabit.com/user/xW7dMKo9tMju27Gir)

conditions strings validation

Given a string, return `true` if its length is even or `false` if the length is odd.

```
oddOrEven("apples") ➞ true
// The word "apples" has 6 characters.
// 6 is an even number, so the program outputs true.
```

```
oddOrEven("pears") ➞ false
// "pears" has 5 letters, and 5 is odd.
// Therefore the program outputs false.
```

`oddOrEven("cherry") ➞ true`

### Time Complexity:
The time complexity of this function is _O(1)_. Accessing the Length property of a string in C# is an _O(1)_ operation because the length is precomputed and stored. The modulus operation and comparison are also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional space that scales with input size; it only needs a constant amount of space for the parameters and return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczP7TpBXvEJBBs7c0T7je_KTh1nMDZY55YKHZFNr-WQbyxxLsQTI4vJ5Ki2RtzcQsXfmpYS1cT-4hZ2SagYGjlBlUO1sFhk7vjRKWZDQw6KyNS732MS7tnlv2U3LzYvc9l102cIYVDbHL3jFLbcdYnWV=w574-h911-s-no-gm?authuser=0)

</details>
