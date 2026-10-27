# 027 Buggy Code2

Fix the code in the code tab to pass this challenge (only syntax errors).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/027%20Buggy%20Code2.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/027%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program27`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program27
{
    public static int Maxnum(int n1, int n2)
    {
#pragma warning disable IDE0046 // Convert to conditional expression
        if (n1 > n2)
        {
            return n1;
        }
        else
        {
            return n2;
        }
#pragma warning restore IDE0046 // Convert to conditional expression
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests27"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(3, 7, 7)]
[TestCase(-1, 0, 0)]
[TestCase(1000, 400, 1000)]
[TestCase(-3, -9, -3)]
[TestCase(88, 90, 90)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#038 Buggy Code 2.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code (Part 2)](https://edabit.com/challenge/4n8qdPPrpyA6QC3Yk)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs language_fundamentals noC#equivalent

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`maxNum(3, 7) ➞ 7`

`maxNum(-1, 0) ➞ 0`

`maxNum(1000, 400) ➞ 1000`

READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity is _O(1)_, a single comparison and a constant-time return; no loops or recursion.
### Space Complexity:
The space complexity is also _O(1)_. Only a constant amount of stack/temporary space is used.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMOp4XiBALrFFIyw9f8J-Kf3f2MW_bzFfL7JrSXo-vdou7tP-p1xHufvcbbYojmGdtE5uCwlpealJ7QR56HLgyCRK9GMh6DvP7ZbfejxmwDKrc52JSDOYJSoeUYkMrii0c_lpOuEwOYgCa-QL1VRXCv=w433-h911-s-no-gm?authuser=0)

</details>
