# 005 Age to Days

Create a function that takes the age in years and returns the age in days.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/005%20Age%20to%20Days.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/005%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program5`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program5
{
    public static int CalcAge(int age) => age * 365;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests5"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(10, 3650, TestName = "{0} years should be converted to {1} days")]
[TestCase(0, 0, TestName = "{0} years should be converted to {1} days")]
[TestCase(73, 26645, TestName = "{0} years should be converted to {1} days")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Convert Age to Days](https://edabit.com/challenge/nkkKguC5TgWnBiMLA)
Published by [MattDESTROYER](https://edabit.com/user/qvCppNAZjAkNdBSu6)

algebra algorithms math

Create a function that takes the age in years and returns the age in days.

`CalcAge(65) ➞ 23725`

`CalcAge(0) ➞ 0`

`CalcAge(20) ➞ 7300`

Use **365 days** as the length of a year for this challenge.

Ignore leap years and days between last birthday and now.

Expect only positive integer inputs.

### Time Complexity
The time complexity of this function is _O(1)_, which is constant time complexity.
Multiplying `age` by 365 is a single arithmetic operation, which does not depend on the input size. Therefore, the function will always complete in constant time.

### Space Complexity
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires space to store the input parameter `age` and the return value (an integer). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMCljt-rZj4LK0rvPlgTYNimtXXxJwDQFDXjk88sjr_qrOZK1GVPtx0IoYJESrau5dS8A0ZCUwUhLnvFVw7Fy912GMM2B3ruvxrvLBw3SJ92wnPZ8mMPYhTF-EFChsA0ZqOu_uxgzUIs8Ij8TrETzjI=w1560-h782-s-no-gm?authuser=4)

</details>
