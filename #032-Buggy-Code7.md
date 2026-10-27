# 032 Buggy Code7

Fix the code in the code tab to pass this challenge (only syntax errors).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/032%20Buggy%20Code7.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/032%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program32`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program32
{
    public static (int, int) Swap(int a, int b)
    {
        return (b, a);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests32"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(100, 200, 200, 100)]
[TestCase(44, 33, 33, 44)]
[TestCase(21, 12, 12, 21)]
[TestCase(10, 20, 20, 10)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code (Part 7)](https://edabit.com/challenge/cXwstTcnD56XqSKgC)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs formatting interview strings noC#equivalent

**Mubashir** wants to swap two given numbers!

It is not returning the right values. Can you help him fix it?

```
a = 100
b = 200
a, b = swap(a, b)
print(a, b) // Should print out "200, 100", but the function prints out "100, 100"
```

`swap(100, 200) ➞ [200, 100]`

`swap(44, 33) ➞ [33, 44]`

`swap(21, 12) ➞ [12, 21]`

### Time Complexity:
The time complexity is _O(1)_, a fixed number of operations (one swap/assignment/tuple construction).
### Space Complexity:
The space complexity is also _O(1)_, a constant amount of stack/temporary space.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMeV5JfpfUmqmbZtkC-2HxpUGuBLmgUxIkrMvvjnrzn66-Rfxzk8gCe4Ct6Vh-6xop4AQn9RPEVixph36HS3zbUhrqU9nIKselfHH7mqXNrlKs79afpx4LLnRaE9QXJGUiazGUvJe4HwdFDF__e9DSH=w417-h911-s-no-gm?authuser=0)

</details>
