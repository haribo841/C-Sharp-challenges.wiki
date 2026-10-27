# 165 Array of Multiples

Create a function that takes two numbers as arguments (num, length) and returns an array of multiples of num until the array length reaches length.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/2%20Medium/165%20Array%20of%20Multiples.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/2%20Medium/165%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program165`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program165
{
    public static int[] ArrayOfMultiples(int num, int length)
    {
        List<int> list = new List<int>(length);
        for (int i = 1; i <= length; i++)
        {
            list.Add(num*i);
        }
        return list.ToArray();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests165"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(7, 5, new int[] { 7, 14, 21, 28, 35 })]
[TestCase(12, 10, new int[] { 12, 24, 36, 48, 60, 72, 84, 96, 108, 120 })]
[TestCase(17, 7, new int[] { 17, 34, 51, 68, 85, 102, 119 })]
[TestCase(630, 14, new int[] { 630, 1260, 1890, 2520, 3150, 3780, 4410, 5040, 5670, 6300, 6930, 7560, 8190, 8820 })]
[TestCase(140, 3, new int[] { 140, 280, 420 })]
[TestCase(7, 8, new int[] { 7, 14, 21, 28, 35, 42, 49, 56 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
