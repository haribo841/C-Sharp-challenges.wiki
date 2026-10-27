# 003 Next Number from the Integer Passed

Create a function that takes a number as an argument, increments the number by +1 and returns the result.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/003%20Next%20Number%20from%20the%20Integer%20Passed.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/003%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program3`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program3
{
    public static int Addition(int num) => num + 1;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests3"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(2, 3, TestName = "{0} incremented by one should be {1}")]
[TestCase(-9, -8, TestName = "{0} incremented by one should be {1}")]
[TestCase(0, 1, TestName = "{0} incremented by one should be {1}")]
[TestCase(100, 101, TestName = "{0} incremented by one should be {1}")]
[TestCase(999, 1000, TestName = "{0} incremented by one should be {1}")]
[TestCase(73, 74, TestName = "{0} incremented by one should be {1}")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Return the Next Number from the Integer Passed](https://edabit.com/challenge/RzkLShpDgDqG3c45H)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

algebra math numbers

Create a function that takes a number as an argument, increments the number by +1 and returns the result.

`Addition(0) ➞ 1`

`Addition(9) ➞ 10`

`Addition(-3) ➞ -2`

* Don't forget to `return` the result.

### Time Complexity
The time complexity of this function is _O(1)_, which is constant time complexity.
Incrementing a number by 1 is a single arithmetic operation that does not depend on the size of the input. Therefore, it will always complete in constant time.

### Space Complexity
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires space to store the input parameter `num` and the return value (an integer), both of which take a fixed amount of space. It does not use any additional memory that would vary with the size of the input.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOo9lQChbKzskN7wSfGhRqBSJQJ0MzqDARFWYkdXJZrXa_fy2YljBokAJDlXkuaYrCmNcs65uykUpO0EO5FLTbzIZroYhQ4sTJinfiJESbui8OjC3iwE_Rpgu9Bdw7oyRU5TBBYLtjmC4QzQDq8TivO=w1560-h782-s-no-gm?authuser=4)

Don’t rely on `++` on a parameter to mutate the caller, beacuse the parameter is a copy unless it’s `ref`.

</details>
