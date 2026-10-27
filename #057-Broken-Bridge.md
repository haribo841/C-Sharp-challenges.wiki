# 057 Broken Bridge

Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/057%20Broken%20Bridge.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/057%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program57`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program57
{
    public static bool IsSafeBridge(string str)
    {
        foreach (char c in str)
        {
            if (c == ' ') return false;
        }
        return true;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests57"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("####", true)]
[TestCase("## ####", false)]
[TestCase("#", true)]
[TestCase("# #", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#051 Broken Bridge.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Broken Bridge](https://edabit.com/challenge/CtRJzrY2aPgoqSFAr)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals strings validation

Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).

`IsSafeBridge("####") ➞ true`

`IsSafeBridge("## ####") ➞ false`

`IsSafeBridge("#") ➞ true`

You can expect the bridge's ends connecting it to its surrounding.

### Time Complexity:
The time complexity of this function is _O(n)_. The function uses the `Contains` method, which in the worst case, scans each character in `str` to find a space.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for temporary variables and the return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNMskSmkTe8HWHUdWWans-nwOLtAlnrO0SgEuMWGHZfPe4s092iylq9zonUwzBwVnBR9yclCKPqyaiOLFLplHH9p9B9E9vIKHqBNiK77l9PQRbZ1K_ZqeqxUWTWJU3M0tKD1k12Y4wTrdmK15-VBETf=w511-h911-s-no-gm?authuser=0)

</details>
