# 046 Nth Even Number

Create a function that takes a number n and returns the nth even number beginning with 0 as the first.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/046%20Nth%20Even%20Number.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/046%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program46`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program46
{
    public static int NthEven(int n) => (n - 1) << 1;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests46"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 0)]
[TestCase(2, 2)]
[TestCase(3, 4)]
[TestCase(100, 198)]
[TestCase(1298734, 2597466)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#040 Nth Even Number.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Nth Even Number](https://edabit.com/challenge/WkH8NtZBLPiwGQJRx)
Published by [Einy](https://edabit.com/user/5f6oSeq4r5WTXLdCQ)

language_fundamentals math numbers

Create a function that takes a number n and returns the nth even number beginning with 0 as the first.

```
 nth_even(1) ➞ 0
# 0 is first even number
```

```
 nth_even(2) ➞ 2
# 2 is second even number
```

`nth_even(100) ➞ 198`

### Time Complexity:
The time complexity of this function is _O(1)_ because calculating the 𝑛th even number involves a single arithmetic operation.

### Space Complexity:
The time complexity of this function is _O(1)_ because it only requires storing a single integer for the output, with no additional data structures needed.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMN93yE0OkdKG1plnK5YdMrTOwLQPzi8ts9dx0SRAiRP2crHYWXj2CMMaOgLNWj-vavzzxL5_MECB-4Ea7Ay3ccNQQbxpHwsLVMQ1c8Cu39AaDCgHhW3J5FaKPt_NYet_HocIMYBjVfX_hXpTUSffp3=w534-h911-s-no-gm?authuser=0)

</details>
