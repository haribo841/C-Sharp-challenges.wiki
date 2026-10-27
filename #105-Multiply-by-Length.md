# 105 Multiply by Length

Create a function to multiply all of the values in an array by the amount of values in the given array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/105%20Multiply%20by%20Length.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/105%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program105`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program105
{
    public static int[] MultiplyByLength(int[] arr)
    {
        for (int i = 0; i < arr.Length; i++)
        {
            arr[i] *= arr.Length;
        }
        return arr;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test105"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 2, 6, 4, 9 }, new int[] { 8, 24, 16, 36 })]
[TestCase(new int[] { 4, 1, 1 }, new int[] { 12, 3, 3 })]
[TestCase(new int[] { 1, 0, 3, 3, 7, 2, 1 }, new int[] { 7, 0, 21, 21, 49, 14, 7 })]
[TestCase(new int[] { 0 }, new int[] { 0 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
