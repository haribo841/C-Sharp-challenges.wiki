# 045 Check Whether a Given Number Is Odd

�owyn has written the function IsOdd() to check if a given number is odd or not. Unfortunately, the function does not return the correct result for all the inputs. Help her fix the error.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/045%20Check%20Whether%20a%20Given%20Number%20Is%20Odd.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/045%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program45`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program45
{
    public static bool IsOdd(int num) => (num & 1) != 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests45"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(-5, true)]
[TestCase(-50, false)]
[TestCase(0, false)]
[TestCase(25, true)]
[TestCase(-19, true)]
[TestCase(12, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#039 Check Whether a Given Number Is Odd.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Fix the Error: Check Whether a Given Number Is Odd](https://edabit.com/challenge/qdvbkS9mkdztX8RRm)
Published by [MattDESTROYER](https://edabit.com/user/qvCppNAZjAkNdBSu6)

bugs data_structures numbers validation

Éowyn has written the function `IsOdd()` to check if a given number is odd or not. Unfortunately, the function does not return the correct result for all the inputs. Help her fix the error.

`IsOdd(-5) ➞ true`

`IsOdd(25) ➞ true`

`IsOdd(0) ➞ false`

All the inputs will only be integers.

### Time Complexity:
The time complexity of this function is _O(1)_ because the modulo operation and comparison are constant-time operations.

### Space Complexity:
The time complexity of this function is _O(1)_ because no additional data structures are used that scale with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMJiRY1y3lVHocQ22kUNT6Q3CzL26OzJ8AiHVYsBlrMtsDoTnc1arpCI820dbJelvhxOgJwyGW8J4H51qenWR1FFznZusqb5R_vI2vF9c-b8rT6-XjR7WsNdVLkMbl8oy5ijPGL0AZMNfSYqGHK0WxO=w659-h911-s-no-gm?authuser=0)

</details>
