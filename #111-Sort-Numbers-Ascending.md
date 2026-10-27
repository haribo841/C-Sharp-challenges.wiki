# 111 Sort Numbers Ascending

Create a function that takes an array of numbers and returns a new array, sorted in ascending order (smallest to biggest). Sort the numbers array in ascending order. If the function's argument is null, an empty array, or undefined; return an empty array. Return a new array of sorted numbers.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/111%20Sort%20Numbers%20Ascending.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/111%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program111`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program111
{
    public static int[] SortNumsAscending(int[] arr)
    {
        int[] a = new int[arr.Length];
        a = arr.Order().ToArray();
        return a;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.FindNeedleTest"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 10, 50, 5 }, new int[] { 1, 2, 5, 10, 50 })]
[TestCase(new int[] { 80, 29, 4, -95, -24, 85 }, new int[] { -95, -24, 4, 29, 80, 85 })]
[TestCase(new int[] { }, new int[] { })]
[TestCase(new int[] { 47, 51, -17, -16, 91, 47, -85, -8, -16, -27 }, new int[] { -85, -27, -17, -16, -16, -8, 47, 47, 51, 91 })]
[TestCase(new int[] { -51, -73, 65, 69, -76, 74, -14 }, new int[] { -76, -73, -51, -14, 65, 69, 74 })]
[TestCase(new int[] { 45, 98, 35, 65, 97, 21, 33 }, new int[] { 21, 33, 35, 45, 65, 97, 98 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
