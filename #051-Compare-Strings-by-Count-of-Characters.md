# 051 Compare Strings by Count of Characters

Create a function that takes two strings as arguments and return either true or false depending on whether the total number of characters in the first string is equal to the total number of characters in the second string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/051%20Compare%20Strings%20by%20Count%20of%20Characters.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/051%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program51`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program51
{
    public static bool Comp(string str1, string str2) => str1.Length == str2.Length;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests51"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("AB", "CD", true)]
[TestCase("ABC", "DE", false)]
[TestCase("hello", "edabit", false)]
[TestCase("meow", "woof", true)]
[TestCase("jrnvjrnnt", "cvjknfjvmfvnfjn", false)]
[TestCase("jkvnjrt", "krnf", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#045 Compare Strings by Count of Characters.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Compare Strings by Count of Characters](https://edabit.com/challenge/QEKnEcp9cC6svyaBi)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

conditions strings validation

Create a function that takes two strings as arguments and return either `true` or `false` depending on whether the total number of characters in the first string is equal to the total number of characters in the second string.

`Comp("AB", "CD") ➞ true`

`Comp("ABC", "DE") ➞ false`

`Comp("hello", "edabit") ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. Accessing the Length property of a string in C# is an _O(1)_ operation because the length is precomputed and stored.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional space that scales with input size; it only needs a constant amount of space for the parameters and return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczN214kxk5IvSt2s2VFjuPEeNIM4I4X0trSVIf4HCFsaUX06E3t4_aF_DFuix24mhYc5XcY0E2zTdsXUTQra65nNZ704sVjklEy4cx1ig8-m8qNYxMyqI4nFgkktZM5zccT_gExoqaY0PknxblZVnC_S=w407-h911-s-no-gm?authuser=0)

</details>
