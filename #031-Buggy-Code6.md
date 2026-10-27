# 031 Buggy Code6

Fix the code in the code tab to pass this challenge (only syntax errors).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/031%20Buggy%20Code6.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/031%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program31`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program31
{
    public static string RemoveNumbers(string str)
    {
        var result = new StringBuilder();

        foreach (var i in str)
        {
#pragma warning disable IDE0078 // Use pattern matching
            if (i < '0' || i > '9')
            {
                result.Append(i);
            }
#pragma warning restore IDE0078 // Use pattern matching
        }

        return result.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests31"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("mubashir1", "mubashir")]
[TestCase("12ma23tt", "matt")]
[TestCase("e1d2a3b4i5t6", "edabit")]
[TestCase("pakistan007", "pakistan")]
[TestCase("ai4653rf53or4235ce", "airforce")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code (Part 6)](https://edabit.com/challenge/ebQDyQYgs9Hd5jo3K)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs formatting interview strings noC#equivalent

**Mubashir** wants to remove numbers from a given string!

Help him by fixing the code in the code tab to pass this challenge. Look at the examples below to get an idea of what the function should do.

`removeNumbers("mubashir1") ➞ "mubashir"`

`removeNumbers("12ma23tt") ➞ "matt"`

`removeNumbers("e1d2a3b4i5t6") ➞ "edabit"`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity is _O(n)_, iterate once over the input string of length _n_. Each `StringBuilder.Append` is amortized _O(1)_, and `ToString()` at the end copies the result (length `m ≤ n`), so total work is _Θ(n)_.

### Space Complexity:
The space complexity is also _O(n)_. `StringBuilder` grows to hold the output (≤ `n` characters) and `ToString()` allocates the final string of size `m`. Aside from a few fixed locals, no other space proportional to `n` is used.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNdgcM7cenHZD7QRF6vAoqbd7iBpjew82npvhAY0CEdHF7vy6kbWcDMo1x2J44GmGNh5ra8PboN9ZGYNRznB_FYO5yYeKVBt23TdZ0VhSOjgrWhezNm_hXLAswWHCHScjz161JvstS6buvWnjzerBA6=w592-h911-s-no-gm?authuser=0)

</details>
