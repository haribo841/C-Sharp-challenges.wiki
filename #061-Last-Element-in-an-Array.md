# 061 Last Element in an Array

Create a function that accepts an array and returns the last item in the array. The array can contain any of C#'s primitive data types.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/061%20Last%20Element%20in%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/061%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program61`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program61
{
    public static object GetLastItem(object[] arr) => arr[^1];
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test61"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new object[] { "Cat", "Dog", "Duck" }, "Duck")]
[TestCase(new object[] { 1, 2, 3 }, 3)]
[TestCase(new object?[] { null }, null)]
[TestCase(new object[] { true, false, false, true }, true)]
[TestCase(new object?[] { 7, "String", false, null, null }, null)]
[TestCase(new object?[] { null }, null)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Return the Last Element in an Array](https://edabit.com/challenge/oMFuP2d4Qr53HG588)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

arrays language_fundamentals validation

Create a function that accepts an array and returns the last item in the array. The array can contain **any** of C#'s primitive data types.

`GetLastItem([1, 2, 3]) ➞ 3`

`GetLastItem(["cat", "dog", "duck"]) ➞ "duck"`

`GetLastItem([true, false, true]) ➞ true`

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. Accessing the last item in an array using an index (e.g., `arr[^1]` or `arr[arr.Length - 1])` is a constant time operation.

### Space Complexity:
The space complexity is _O(1)_. The function does not allocate any additional space apart from storing the reference to the last element, which does not depend on the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ewizaW3x)

</details>
