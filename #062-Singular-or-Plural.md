# 062 Singular or Plural

Create a function that takes in a word and determines whether or not it is plural. A plural word is one that ends in "s".

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/062%20Singular%20or%20Plural.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/062%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program62`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program62
{
    public static bool IsPlural(string word) => word[^1] == 's';
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test62"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("dudes", true)]
[TestCase("flowers", true)]
[TestCase("checks", true)]
[TestCase("varies", true)]
[TestCase("efforts", true)]
[TestCase("mood", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Is the Word Singular or Plural?](https://edabit.com/challenge/virMEraL59KKGQdDv)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

conditions strings validation

Create a function that takes in a word and determines whether or not it is plural. A plural word is one that ends in "s".

`IsPlural("changes") ➞ true`

`IsPlural("change") ➞ false`

`IsPlural("dudes") ➞ true`

`IsPlural("magic") ➞ false`

Don't forget to `return` the result.

Remember that return `true` _(boolean)_ is not the same as return `"true"` _(string)_.

This is an oversimplification of the English language. We are ignoring edge cases like "goose" and "geese", "fungus" and "fungi", etc.

### Time Complexity:
The time complexity is _O(1)_. Accessing the last character of a string (`word[^1]` or `word[word.Length - 1]`) is a constant time operation.

### Space Complexity:
The space complexity is _O(1)_. The function uses no extra space apart from the input and a few fixed-size variables.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:kr2kg0lu)

</details>
