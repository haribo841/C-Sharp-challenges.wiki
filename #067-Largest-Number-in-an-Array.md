# 067 Largest Number in an Array

Create a function that takes an array of numbers. Return the largest number in the array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/067%20Largest%20Number%20in%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/067%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program67`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program67
{
    public static int FindLargestNum(int[] arr)
    {
        if (arr.Length == 0)
        {
            throw new InvalidOperationException("Array is empty.");
        }

        int largest = arr[0];
        for (int i = 1; i < arr.Length; i++)
        {
            if (arr[i] > largest)
            {
                largest = arr[i];
            }
        }
        return largest;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests67"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 4, 5, 1, 3 }, 5)]
[TestCase(new int[] { 13, 27, 18, 26 }, 27)]
[TestCase(new int[] { 32, 35, 37, 39 }, 39)]
[TestCase(new int[] { 1000, 1001, 857, 1 }, 1001)]
[TestCase(new int[] { 27364, 837363, 736736, 73635 }, 837363)]
[TestCase(new int[] { 30, 2, 40, 3 }, 40)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Find the Largest Number in an Array](https://edabit.com/challenge/4huAhWBE7f3asEFAz)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

arrays loops numbers sorting

Create a function that takes an array of numbers. Return the largest number in the array.

`findLargestNum([4, 5, 1, 3]) ➞ 5`

`findLargestNum([300, 200, 600, 150]) ➞ 600`

`findLargestNum([1000, 1001, 857, 1]) ➞ 1001`

Expect either a positive number or zero (there are no negative numbers).

### Time Complexity:
The time complexity of this function is _O(n)_. The function iterates through the array exactly once, performing a comparison operation for each element.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a single variable largest for computation. No additional data structures are used.
![flowchart](https://lh3.googleusercontent.com/pw/AP1GczM1ags0qZmXbZn9tsVzEtZTbIcMtVfsmFcR_Mwas95d1hIbERX_An0t2BDJFtt-exQFCoJbULOarhohYqD2MAd54Ih707gvi7n3yAl8Vz7x9lWVCF01MJT_mqgHxAY9Om6WZqOFhSp1-UrceSqPrbIB=w972-h911-s-no-gm?authuser=4)

</details>
