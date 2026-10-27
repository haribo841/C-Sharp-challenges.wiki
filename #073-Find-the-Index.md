# 073 Find the Index

Create a function that finds the index of a given item.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/073%20Find%20the%20Index.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/073%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program73`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program73
{
    public static int Search(int[] arr, int item)
    {
        for (int i = 0; i < arr.Length; i++)
        {
            if (arr[i] == item)
            {
                return i;
            }
        }

        return -1; // Item not found
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests73"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 5, 3 }, 5, 1)]
[TestCase(new int[] { 9, 8, 3 }, 3, 2)]
[TestCase(new int[] { 1, 2, 3 }, 4, -1)]
[TestCase(new int[] { 1, 5, 3, 10, 17, 20, -6 }, 20, 5)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
