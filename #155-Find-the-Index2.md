# 155 Find the Index2

Create a function that searches for the index of a given item in an array using recursion. If the item is present, it should return the index, otherwise, it should return -1.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/155%20Find%20the%20Index2.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/155%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program155`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program155
{
    public static int Search(int[] arr, int item)
    {
        int index = 0;

        int Search(int[] arr, int item)
        {
            if (arr[index] == item)
            {
                int currentIndex = index;
                index = 0; // Reset index before returning
                return currentIndex;
            }
            if (arr.Length == index + 1)
            {
                index = 0; // Reset index before returning
                return -1;
            }
            else
            {
                index++;
                return Search(arr, item);
            }

        }
        return Search(arr, item);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests155"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 1, 2, 3, 4 }, 3, 2)]
[TestCase(new int[] { 2, 4, 6, 8, 10 }, 8, 3)]
[TestCase(new int[] { 1, 3, 5, 7, 9 }, 11, -1)]
[TestCase(new int[] { 1, 5, 7, 11, 25, 100, 200, 350 }, 5, 1)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
