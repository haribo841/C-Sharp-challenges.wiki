# 066 Smallest Number in an Array

Create a function that takes an array of numbers and returns the smallest number in the set.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/066%20Smallest%20Number%20in%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/066%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program66`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program66
{
    public static double FindSmallestNum(double[] arr)
    {
        if (arr.Length == 0)
        {
            throw new InvalidOperationException("Array is empty.");
        }

        double smallest = arr[0];
        for (int i = 1; i < arr.Length; i++)
        {
            if (arr[i] < smallest)
            {
                smallest = arr[i];
            }
        }
        return smallest;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests66"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new double[] { 34, 15, 88, 2 }, 2)]
[TestCase(new double[] { 34, -345, -1, 100 }, -345)]
[TestCase(new double[] { -76, 1.345, 1, 0 }, -76)]
[TestCase(new double[] { 0.4356, 0.8795, 0.5435, -0.9999 }, -0.9999)]
[TestCase(new double[] { 7, 7, 7 }, 7)]
[TestCase(new double[] { 4, 6, 1, 3, 4, 5, 5, 1 }, 1)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Find the Smallest Number in an Array](https://edabit.com/challenge/8B5JC7YRG5FASd9AK)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

arrays loops numbers sorting

Create a function that takes an array of numbers and returns the smallest number in the set.

`FindSmallestNum([34, 15, 88, 2]) ➞ 2`

`FindSmallestNum([34, -345, -1, 100]) ➞ -345`

`FindSmallestNum([-76, 1.345, 1, 0]) ➞ -76`

`FindSmallestNum([0.4356, 0.8795, 0.5435, -0.9999]) ➞ -0.9999`

`FindSmallestNum([7, 7, 7]) ➞ 7`

Test cases contain decimals.

### Time Complexity:
The time complexity of this function is _O(n)_. The function iterates through the array exactly once, performing a comparison operation for each element.

### Space Complexity:
The time complexity of this function is _O(1)_, because it uses a constant amount of additional memory, regardless of the size of the input array.
![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPhubr3-nq6JkyUhChTwruHzHMSMHu_zXBWFGD7pzjMaLqz993pgRGmcYjlaOF6HVEH5PHxsALnBTRXO0z5nWKgsXuDF5KaiLrsbwF8KLQd6PeNCbX92seA-3Z4RY2D_qt1OIFThpMgOQy-my7B4Wz4=w972-h911-s-no-gm?authuser=4)

</details>
