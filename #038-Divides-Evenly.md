# 038 Divides Evenly

Given two integers, a and b, return true if a can be divided evenly by b. Return false otherwise.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/038%20Divides%20Evenly.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/038%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program38`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program38
{
    public static bool DividesEvenly(int a, int b) => a % b == 0;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests38"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(98, 7, true)]
[TestCase(87, 49, false)]
[TestCase(34, 14, false)]
[TestCase(78, 6, true)]
[TestCase(30, 4, false)]
[TestCase(87, 73, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#031 Divides Evenly.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Divides Evenly](https://edabit.com/challenge/ghJ7G5jtKprtjfep2)
Published by [Sover David](https://edabit.com/user/az4cHcNAEbzZwEdpR)

math numbers validation

Given two integers, `a` and `b`, return `true` if `a` can be divided evenly by `b`. Return `false` otherwise.

```
dividesEvenly(98, 7) ➞ true
// 98/7 = 14
```

```
dividesEvenly(85, 4) ➞ false
// 85/4 = 21.25
```

`a` will always be greater than or equal to `b`.

### Time Complexity:
The time complexity of `dividesEvenly` is _O(1)_. The function performs a single modulus operation (`a % b`), which completes in constant time, regardless of the values of `a` and `b`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`a` and `b`) and the return value (a boolean). No additional space is used that varies with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPKpzEvQwro271LrKAinaSsBTU7lVcWmsXfH3VzYrJgnccovTZI6s5c6yljuCfTyaW1EEVGatkXG6wmmexNIXSis5oC0cEUI_BQg0ckoIe_IDyRJWA-ZJjru3eE5VMlzsudAe8gx-BDPv-VzTHjHlyd=w713-h911-s-no-gm?authuser=0)

</details>
