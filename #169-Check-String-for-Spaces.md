# 169 Check String for Spaces

Create a function that returns true if a string contains any spaces.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/169%20Check%20String%20for%20Spaces.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/169%20Test.cs) | [Catalog](Home)

## Approach

Look for the literal space character. This is deliberately not a test for every Unicode whitespace character.

## Current implementation

The excerpt below is from `Program169`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program169
{
    public static bool HasSpaces(string str)
    {
        foreach (char c in str)
        {
            if (c == ' ')
            {
                return true;
            }
        }
        return false;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests169"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Foo", false)]
[TestCase("Foo bar", true)]
[TestCase("Foo ", true)]
[TestCase(" Foo", true)]
[TestCase(" ", true)]
[TestCase("", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#056 Check String for Spaces.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Check String for Spaces](https://edabit.com/challenge/RhjB3ckgMXiW5xdTB)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

strings validation

Create a function that returns `true` if a string contains any spaces.

`HasSpaces("hello") ➞ false`

`HasSpaces("hello, world") ➞ true`

`HasSpaces(" ") ➞ true`

`HasSpaces("") ➞ false`

`HasSpaces(",./!@#") ➞ false`

An empty string does not contain any spaces.

Try doing this without RegEx.

### Time Complexity:
The time complexity is _O(n)_, where 𝑛 is the length of the string `str`. In the worst case, the function may need to check every character (e.g., if there are no spaces). In the best case (if the first character is a space), it returns immediately.

### Space Complexity:
The space complexity is _O(1)_ because the function only uses a fixed amount of space for a few variables, regardless of the length of the input string.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:3J8FRqG3)

//Create a function that returns true if a string contains any spaces.

</details>
