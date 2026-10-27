# 059 Length of a String

Write a function that returns the length of a string. Make your function recursive.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/059%20Length%20of%20a%20String.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/059%20Test.cs) | [Catalog](Home)

## Approach

Count one UTF-16 code unit per recursive step, using an index and accumulator instead of allocating shorter strings. The empty string returns zero.

## Current implementation

The excerpt below is from `Program59`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program59
{
    public static int Length(string str)
    {
        if (str == null) return 0;

        int Helper(int index, int acc) => index >= str.Length ? acc : Helper(index + 1, acc + 1);
        return Helper(0, 0);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests59"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("apple", 5)]
[TestCase("make", 4)]
[TestCase("a", 1)]
[TestCase("", 0)]
[TestCase("C#", 2)]
[TestCase("ąęć", 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#053 Length of a String.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Recursion: Length of a String](https://edabit.com/challenge/fqKzsrRhRMWM2TS6C)
Published by [Bjarte](https://edabit.com/user/LLMLqdu88FJrqPENo)

language_fundamentals recursion strings

Write a function that returns the length of a string. **Make your function recursive.**

`Length("apple") ➞ 5`

`Length("make") ➞ 4`

`Length("a") ➞ 1`

`Length("") ➞ 0`

### Time Complexity:
Each call to `Length` makes a recursive call with a string one character shorter than the previous call. Therefore, the function makes 𝑛 recursive calls for a string of length 𝑛. The substring-recursive is _O(n²)_, the other recursive forms are _O(n)_.

### Space Complexity:
Each recursive call adds a new frame to the call stack. For a string of length 𝑛, there will be 𝑛 frames on the stack before reaching the base case, so the space complexity is the substring-recursive is _O(n²)_ (allocations) + _O(n)_ stack; index-recursive and non-tail recursive are _O(n)_ stack; tail-recursive is _O(n)_ stack in practice on .NET (because TCO is not guaranteed) but _O(1)_ stack if a runtime/JIT guaranteed tail-call elimination is applied.

Approach | Time | Aux. Space | Call-stack | Tail? | Allocations
-- | -- | -- | -- | -- | --
Substring recursive | O(n²) | O(n²) (peak) | O(n) | No | Yes (many strings)
Index recursive (non-tail) | O(n) | O(1) heap, O(n) stack | O(n) | No | No
Tail-recursive (accumulator) | O(n) | O(1) algorithmic; O(n) stack on .NET | O(n) (practical) | Yes (in shape) | No
Duplicate non-tail | O(n) | O(1) heap, O(n) stack | O(n) | No | No

Substring recursive

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOQZo9Mh7lBDHBUwikExkdv-DjS9lbImvuvsdcyuGgzg1i475hqT74d_8Ic0SPyQXfLRnAZQhP-MRCJ2KL8qEkEqulCppa6JxD6s0OiDU-SR6dDYOt_ssxLWpgxUahBr0PXjgRhxXu0Wd9P1CzZhT8M=w362-h911-s-no-gm?authuser=0))

Index recursive (non-tail)

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOjMgnL86QhJ3Hhs96KOj09fdSvo_F6ZyjnETxv859FrW4gub3psiKGv0n7TwkbyBrEV3_BpThHxScdqcJ2NYoQXl35vwntvzfAihHnLXRQoUCOgTclWVFC-RhhJoBmJDibZdi8sUaclN7KtJ5Hcdid=w406-h911-s-no-gm?authuser=0)

Tail-recursive (accumulator)

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNSF96X3ffg5wTUsgsUr95r2xxzGoJGg2TP9wqVhz3O2xEWWm4K2ha-aNMpQ6l7uQzZCP6gFCyWiHoNkZ8oqFRG0Xxf0xXYL91YJtUy8o1cG8-i0IP8XnuAdfnVTyeD28q45riqt4BqpW_yVrxrQuyi=w552-h911-s-no-gm?authuser=0)

Duplicate non-tail

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczP8dlDlMwXMpUGCjYRMM-uHRpX27--6dzo4sC-eZcJBtpDCqldBUsmya1CR7GhNSNOXMMRs0JxuhKILyVPOiOrgZ7M4nsBIAoVn3S3L0gkVcW6bZhJw3X7bG7yFGautUjMK_yneO1JfhCMLe-hrrU0o=w393-h911-s-no-gm?authuser=0)

</details>
