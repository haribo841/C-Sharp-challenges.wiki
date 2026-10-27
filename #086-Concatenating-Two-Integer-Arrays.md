# 086 Concatenating Two Integer Arrays

Create a function to concatenate two integer arrays.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/086%20Concatenating%20Two%20Integer%20Arrays.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/086%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program86`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program86
{
    public static int[] ConcatArrays(int[] arr1, int[] arr2)// => arr1.Concat(arr2).ToArray(); slower
    {
        {
            int[] result = new int[arr1.Length + arr2.Length];
            Array.Copy(arr1, result, arr1.Length);
            Array.Copy(arr2, 0, result, arr1.Length, arr2.Length);
            return result;
        }
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests86"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 3, 5 }, new int[] { 2, 6, 8 }, new int[] { 1, 3, 5, 2, 6, 8 })]
[TestCase(new int[] { 7, 8 }, new int[] { 10, 9, 1, 1, 2 }, new int[] { 7, 8, 10, 9, 1, 1, 2 })]
[TestCase(new int[] { 4, 5, 1 }, new int[] { 3, 3, 3, 3, 3 }, new int[] { 4, 5, 1, 3, 3, 3, 3, 3 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
