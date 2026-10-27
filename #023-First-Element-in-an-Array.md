# 023 First Element in an Array

Create a function that takes an array containing only values of the same type and return the first element.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/023%20First%20Element%20in%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/023%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program23`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program23
{
    public static object GetFirstValue(object[] arr) => arr[0];
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests23"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new object[] { 5, 6, 7 }, 5)]
[TestCase(new object[] { "Semiramis", "Gaia", "Hypatia" }, "Semiramis")]
[TestCase(new object[] { -500, 0, 500 }, -500)]
[TestCase(new object[] { 'n', 'm', 'v' }, 'n')]
[TestCase(new object[] { 3.3, 4.4, 5.5 }, 3.3)]
[TestCase(new object[] { true, false, true }, true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#023 First Element in an Array.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [First Element in an Array](https://edabit.com/challenge/HEWXeauE6aW2dh4fg)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

arrays language_fundamentals

Create a function that takes an array containing only values of the same type and return the first element.

`GetFirstValue([5, 6, 7]) ➞ 5`

`GetFirstValue(["Semiramis", "Gaia", "Hypatia"]) ➞ "Semiramis"`

`GetFirstValue([true, false, true]) ➞ true`

The first element in an array always has an index of 0.

### Time Complexity:
The time complexity of `getFirstValue` is _O(1)_, or constant time. Accessing the first element of an array (`arr[0]`) is a direct operation and does not depend on the size of the array. Therefore, it always completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function does not use any additional memory that scales with the input size; it simply returns a reference to the first element of the input array.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOcZ8Hklltucs1eIxFeL30E0flg8lDgAthdpJ4o3KVG5L3T0tMG-8vQDJY-kdMQB6pmWp2bjowffvyleLLm2oIhhOAZDyQWqs6sNWSYBpO5p-xw7wvBSQUWC81QBkJJSFzwU9bDE191ut7iq2D_Y5EI=w866-h911-s-no-gm?authuser=0)

* `Index` methods showed the fastest execution times, with consistently achieving the shortest mean times, ranging from **0.89 to 1.07 ns**.
* `First` methods averaged around **34–39 ns**.
* `FirstOrDefault` methods exhibited the longest execution times, with means ranging from **40.95 to 64.35 ns**. These methods performed around 40-60 times slower than `Index`.

</details>
