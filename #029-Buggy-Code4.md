# 029 Buggy Code4

Emmy has written a function that returns a greeting to users. However, she's in love with Mubashir, and would like to greet him slightly differently. She added a special case in her function, but she made a mistake. Can you help her?

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/029%20Buggy%20Code4.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/029%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program29`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program29
{
    public static string Greeting(string name)
    {
#pragma warning disable IDE0046 // Convert to conditional expression
        if (name == "Mubashir")
        {
            return "Hello, my Love!";
        }
#pragma warning restore IDE0046 // Convert to conditional expression
        return "Hello, " + name + "!";
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests29"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Matt", "Hello, Matt!")]
[TestCase("Helen", "Hello, Helen!")]
[TestCase("Mubashir", "Hello, my Love!")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code (Part 4)](https://edabit.com/challenge/uEHqNqt7MBEvn9QKa)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs conditions strings

Emmy has written a function that returns a greeting to users. However, she's in love with **Mubashir**, and would like to greet him slightly differently. She added a special case in her function, but she made a mistake.

Can you help her?

`greeting("Matt") ➞ "Hello, Matt!"`

`greeting("Helen") ➞ "Hello, Helen!"`

`greeting("Mubashir") ➞ "Hello, my Love!"`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity of `cubes` is _O(n)_, where 𝑛 is the length of the input string name. The function checks if `name` equals `"Mubashir"`, which is an _O(n)_ operation due to string comparison. Then, in the general greeting case, concatenation of the strings also takes _O(n)_ time, making the overall complexity _O(n)_.

### Space Complexity:
The space complexity is also _O(n)_, where 𝑛 is the length of the input string `name`. The function constructs a new string for the greeting, which has a size proportional to `name`.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNYumbmQ162uysb6bnhBxqSNKlUSeR1SfvrgBETvIzKjw-Ve0PrtY1zKEadDnXj4kp-rUcGOq_nrn1G6on9Aa4WOW0KIiDZHmebO7dQCwV73-8INCk8aJLaMT1HecWJc-V_Yh2C54A2dOgQPZXChHEV=w588-h911-s-no-gm?authuser=0)

</details>
