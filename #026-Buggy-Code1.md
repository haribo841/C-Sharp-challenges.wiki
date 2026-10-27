# 026 Buggy Code1

Fix the code in the code tab to pass this challenge (only syntax errors).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/026%20Buggy%20Code1.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/026%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program26`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program26
{
    public static int Cubes(int a)
    {
        return a * a * a;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests26"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2, 8)]
[TestCase(3, 27)]
[TestCase(4, 64)]
[TestCase(5, 125)]
[TestCase(10, 1000)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#026 Buggy Code1.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code (Part 1)](https://edabit.com/challenge/fQp4JGfGhvEY5DTdb)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs language_fundamentals noC#equivalent

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`cubes(3) ➞ 27`

`cubes(5) ➞ 125`

`cubes(10) ➞ 1000`

READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity is _O(1)_, a fixed number of arithmetic operations (no loops or recursion).
### Space Complexity:
The space complexity is also _O(1)_. Constant stack/temporary usage; no allocations proportional to input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPK-RilmEZ9f7jxzGPcNYMr79V5ca5zhIryNZP7U-86xtzEfc1arC0mNJ6eGbdRL9pZR1maOshZ9NT8w6Fh-Yhw2hISB_EMRuvna8rcfdndm2HLOXFlX2_jxfs_9GFfiwRZgRz8hkCB74ZF0w7ydiT9=w431-h911-s-no-gm?authuser=0)

</details>
