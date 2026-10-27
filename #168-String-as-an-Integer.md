# 168 String as an Integer

Create a function that takes a string and returns it as an integer.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/168%20String%20as%20an%20Integer.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/168%20Test.cs) | [Catalog](Home)

## Approach

Accumulate decimal digits from left to right. This exercise's implementation assumes a digit-only input string rather than defining a general-purpose number parser.

## Current implementation

The excerpt below is from `Program168`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program168
{
    public static int StringInt(string txt)
    {
        int result = 0;
        for (int i = 0; i < txt.Length; i++)
        {
            // Convert the character to its integer value
            int digit = txt[i] - '0';
            result = result * 10 + digit;
        }
        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests168"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("6", 6)]
[TestCase("2", 2)]
[TestCase("10", 10)]
[TestCase("666", 666)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#055 String as an Integer.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Return a String as an Integer](https://edabit.com/challenge/fERoxYvMb5QQkzBML)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals numbers strings

Create a function that takes a string and returns it as an integer.

`StringInt("6") ➞ 6`

`StringInt("1000") ➞ 1000`

`StringInt("12") ➞ 12`

All numbers will be whole.

All numbers will be positive.

### Time Complexity:
The time complexity is _O(n)_, where 𝑛 is the length of the input string. This complexity results from iterating over each character in the string exactly once to parse the number (both `int.Parse` and `Convert.ToInt32` and manual approaches).

### Space Complexity:
The space complexity is _O(1)_ because the function only uses a fixed amount of extra space (for `result`, `sign`, and `index` variables), regardless of the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:KPj4EPFz)

 Typically use of `int.Parse(txt)` or `Convert.ToInt32(txt)` internally to perform the conversion. Manually parsing the string to convert it to an integer process is essentially broken down into two parts:

1. **Checking and Handling Signs**: The function identifies whether the string represents a positive or negative number.
2. **Parsing Each Character**: It iterates over each character in the string (ignoring the sign if present), and for each valid digit character, it updates the `result` by multiplying the current result by 10 and adding the integer value of the current character.

More refined approach:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:WpsexNCk)

//Create a function that takes a string and returns it as an integer.

</details>
