# 173 Slice of Pie

Create a function that determines whether or not it's possible to split a pie fairly given these three parameters: Total number of slices. Number of recipients. How many slices each person gets.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/173%20Slice%20of%20Pie.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/173%20Test.cs) | [Catalog](Home)

## Approach

Compare the available slices with the number of people multiplied by slices per person.

## Current implementation

The excerpt below is from `Program173`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program173
{
    public static bool EqualSlices(int total, int people, int each) => total >= people * each;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test60"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(8, 3, 2, true)]
[TestCase(8, 3, 3, false)]
[TestCase(24, 12, 2, true)]
[TestCase(5, 6, 1, false)]
[TestCase(5, 0, 100, true)]
[TestCase(15, 2, 7, true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#060 Slice of Pie.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Slice of Pie](https://edabit.com/challenge/9tTqTYFzSEPC6me4u)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

algebra math validation

Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:

1. Total number of slices.
2. Number of recipients.
3. How many slices each person gets.

The function will be in this form:

`EqualSlices(total slices, no. recipients, slices each)`

```
EqualSlices(11, 5, 2) ➞ true
// 5 people x 2 slices each = 10 slices < 11 slices
```

```
EqualSlices(11, 5, 3) ➞ false
// 5 people x 3 slices each = 15 slices > 11 slices
```

`EqualSlices(8, 3, 2) ➞ true`

`EqualSlices(8, 3, 3) ➞ false`

`EqualSlices(24, 12, 2) ➞ true`

Return (trivially) `true` if there are zero people.

It's fine not to use the entire pie.

All test parameters are integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. The function performs only a **single arithmetic multiplication and comparison**, regardless of input size.

### Space Complexity:
The space complexity is _O(1)_. The function does not allocate additional space; it only uses a few integer variables to store intermediate results.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:fYCZlv1A)

//Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:
//Total number of slices.
//Number of recipients.
//How many slices each person gets.

</details>
