# 024 Hours and Minutes into Seconds

Write a function that takes two integers (hours, minutes), converts them to seconds, and adds them.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/024%20Hours%20and%20Minutes%20into%20Seconds.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/024%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program24`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program24
{
    public static int Convert(int hours, int minutes) => (hours * 60 + minutes) * 60;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests24"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 0, 3600, TestName = "{0} hour and {1} minutes makes {2} seconds")]
[TestCase(1, 3, 3780, TestName = "{0} hour and {1} minutes makes {2} seconds")]
[TestCase(0, 30, 1800, TestName = "{0} hour and {1} minutes makes {2} seconds")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#024 Hours and Minutes into Seconds.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Convert Hours and Minutes into Seconds](https://edabit.com/challenge/w4zoyCnvRGspesAxZ)
Published by [Robert Halliday](https://edabit.com/user/jAF3wf755tumsRz3P)

language_fundamentals math

Write a function that takes two integers (`hours`, `minutes`), converts them to seconds, and adds them.

`Convert(1, 3) ➞ 3780`

`Convert(2, 0) ➞ 7200`

`Convert(0, 0) ➞ 0`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `convert` is _O(1)_, or constant time. The function performs a fixed number of operations (two multiplications and one addition), which are independent of the values of `hours` and `minutes`. Therefore, it always completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`hours` and `minutes`) and the return value (an integer). No additional space is required that scales with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNNpr0KHu2HahGfw8pFu8uPeEmgJRiouaBxRpaGuuYMz0Dn12-NslJuVCq9svbOac25qBsE5Ae-cs38nqAyKeIHVhC2LqzLWDxuBDxI_-LfPAU5RZEes7rvDlvLDoQKPdUU2WSYTjqMUq9b7-0UxzN8=w345-h911-s-no-gm?authuser=0)

</details>
