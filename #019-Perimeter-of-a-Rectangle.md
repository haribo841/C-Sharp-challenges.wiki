# 019 Perimeter of a Rectangle

Create a function that takes length and width and finds the perimeter of a rectangle.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/019%20Perimeter%20of%20a%20Rectangle.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/019%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program19`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program19
{
    public static int FindPerimeter(int length, int width) => (length + width)*2;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests19"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(6, 7, 26, TestName = "length of {0} and width {1} will give perimeter of {2}")]
[TestCase(20, 10, 60, TestName = "length of {0} and width {1} will give perimeter of {2}")]
[TestCase(2, 9, 22, TestName = "length of {0} and width {1} will give perimeter of {2}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Find the Perimeter of a Rectangle](https://edabit.com/challenge/5JzZhNdpRkDKsWwFW)
Published by [Robert Halliday](https://edabit.com/user/jAF3wf755tumsRz3P)

geometry language_fundamentals math numbers

Create a function that takes `length` and `width` and finds the perimeter of a rectangle.

`FindPerimeter(6, 7) ➞ 26`

`FindPerimeter(20, 10) ➞ 60`

`FindPerimeter(2, 9) ➞ 22`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `findPerimeter` is _O(1)_, or constant time. The function performs one addition and one multiplication, which are basic arithmetic operations that do not depend on the size of the input values. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters `length` and `width` and the return value (an integer). No additional space is required that varies with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNeMkNwfvDc65t3tO14Bw5HRnrhjhvGKDyH5KLMkhsNUecRpznsDPixua5OmGPuZ6FJT5hzhc0-mh3-YrHwyCqPX0uxqtqPSOW8l3-jbA5TBfPT8mZnOI_3mZdd_1bzF28yXllNRxw5bRtnTKHNwusv=w1560-h782-s-no-gm?authuser=4)

</details>
