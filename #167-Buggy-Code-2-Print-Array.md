# 167 Buggy Code 2 Print Array

Look at the examples below to get an idea of what the function should do.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/167%20Buggy%20Code%202%20Print%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/167%20Test.cs) | [Catalog](Home)

## Approach

Append the integers from one through the supplied upper bound to a new list. Nonpositive bounds produce an empty list.

## Current implementation

The excerpt below is from `Program167`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program167
{
    public static List<int> PrintArray(int number)
    {
        List<int> array = new List<int>();

        for (int counter = 1; counter <= number; counter++)
        {
            array.Add(counter);
        }

        return array;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests167"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, new int[] { 1 })]
[TestCase(2, new int[] { 1, 2 })]
[TestCase(6, new int[] { 1, 2, 3, 4, 5, 6 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#038 Buggy Code 2.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Buggy Code (Part 5)](https://edabit.com/challenge/RdEdQh4kDn8BLhBbf)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs data_structures loops numbers

**Mubashir** created an infinite loop! Help him by fixing the code in the code tab to pass this challenge. Look at the examples below to get an idea of what the function should do.

`printArray(1) ➞ [1]`

`printArray(3) ➞ [1, 2, 3]`

`printArray(6) ➞ [1, 2, 3, 4, 5, 6]`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity of this function is _O(n)_, where 𝑛 is the input value `number`. This is because we iterate from 1 to `number`, adding each integer to the list.

### Space Complexity:
The time complexity of this function is _O(n)_, where 𝑛 is the input value `number`. This is because we iterate from 1 to `number`, adding each integer to the list.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:XtQ6S4wY)

//Look at the examples below to get an idea of what the function should do.

</details>
