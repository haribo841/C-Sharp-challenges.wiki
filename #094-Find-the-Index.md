# 094 Find the Index

Create a function that takes an array and a string as arguments and returns the index of the string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/094%20Find%20the%20Index.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/094%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program94`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program94
{
    public static int FindIndex(string[] arr, string str)
    {
        int left = 0;
        int right = arr.Length - 1;
        while (left <= right)
        {
            int mid = left + (right - left) / 2;
            if (string.Compare(arr[mid], str) == 0) return mid; // Found the string at index 'mid'
            else if (string.Compare(arr[mid], str) < 0)  left = mid + 1; // Search the right half
            else right = mid - 1; // Search the left half
        }
        return -1; // String not found in the array
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests94"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new string[] { "abc", "ghj", "banana", "grape" }, "grape", 3)]
[TestCase(new string[] { "a", "b", "c", "d", "e", "f" }, "f", 5)]
[TestCase(new string[] { "hi", "edabit.com", "testcase", "validstring" }, "edabit.com", 1)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
