# 133 Eliminate Odd Numbers within an Array

Create a function that takes an array of numbers and returns only the even values.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/133%20Eliminate%20Odd%20Numbers%20within%20an%20Array.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/133%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program133`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program133
{
    public static int[] NoOdds(int[] arr)
    {
        List<int> result = new();
        for (int i = 0; i < arr.Length; i++)
        {
            if ((arr[i] & 1) == 0)
            {
                result.Add(arr[i]);
            }
        }
        return result.ToArray();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests133"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4, 5, 6, 7, 8 }, new int[] { 2, 4, 6, 8 })]
[TestCase(new int[] { 43, 65, 23, 89, 53, 9, 6 }, new int[] { 6 })]
[TestCase(new int[] { 718, 991, 449, 644, 380, 440 }, new int[] { 718, 644, 380, 440 })]
[TestCase(new int[] { 148, 6, 16, 85 }, new int[] { 148, 6, 16 })]
[TestCase(new int[] { 9, 49, 23 }, new int[0])]
[TestCase(new int[] { 34, 43, 32, 49, 40 }, new int[] { 34, 32, 40 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
