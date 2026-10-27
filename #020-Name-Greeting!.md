# 020 Name Greeting!

Create a function that takes a name and returns a greeting in the form of a string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/020%20Name%20Greeting%21.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/020%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program20`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program20
{
    public static string HelloName(string name) => $"Hello {name}!";
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests20"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Gerald", "Hello Gerald!")]
[TestCase("Fatima", "Hello Fatima!")]
[TestCase("Ed", "Hello Ed!")]
[TestCase("Tiffany", "Hello Tiffany!")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Name Greeting!](https://edabit.com/challenge/Xu35uEo7JdGP35AKF)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

formatting language_fundamentals strings

Create a function that takes a name and returns a greeting in the form of a string.

`HelloName("Gerald") ➞ "Hello Gerald!"`

`HelloName("Tiffany") ➞ "Hello Tiffany!"`

`HelloName("Ed") ➞ "Hello Ed!"`

The input is always a name (as string).

Don't forget the exclamation mark!

### Time Complexity:
The time complexity of `helloName` is _O(n)_, , where 𝑛 is the length of the input string `name`. This is because concatenating strings involves creating a new string with a length that includes `"Hello "`, `name`, and `"!"`. The time required to create this new string depends linearly on the length of `name`.

### Space Complexity:
The space complexity is also _O(n)_, where 𝑛 is the length of the input string `name`. The function creates a new string to hold the result, which has a length proportional to `name`. Therefore, the space required grows linearly with the length of the input string.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPgznpAsuEBJNNE6ow1NBE7x3pFaNUWxBTUIBxMWqgi0nqpJ_r6BeVpczmaDtlcZ2jEqElIRODIDk8fgBV9W5thuHKUt9HQbPil09dwSufOtYsNFJzdsYuYtx5EaEcPxQaHhujm3ICPdlBDsP7qdC5l=w1560-h782-s-no-gm?authuser=4)

</details>
