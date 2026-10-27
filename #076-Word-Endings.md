# 076 Word Endings

Create a function that adds a string ending to each member in an array.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/076%20Word%20Endings.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/076%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program76`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program76
{
    public static string[] AddEnding(string[] arr, string ending)
    {
        string[] result = new string[arr.Length];
        int maxLength = 0;

        // Find the maximum length of strings in the input array
        foreach (string str in arr)
        {
            if (str.Length > maxLength)
                maxLength = str.Length;
        }

        // Pre-allocate memory for the result strings
        for (int i = 0; i < arr.Length; i++)
        {
            result[i] = new string(' ', maxLength + ending.Length);
        }

        // Process the strings in parallel
        Parallel.For(0, arr.Length, i =>
        {
            result[i] = arr[i] + ending;
        });

        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests76"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new string[] { "clever", "meek", "hurried", "nice" }, "ly", new string[] { "cleverly", "meekly", "hurriedly", "nicely" })]
[TestCase(new string[] { "new", "pander", "scoop" }, "er", new string[] { "newer", "panderer", "scooper" })]
[TestCase(new string[] { "bend", "sharpen", "mean" }, "ing", new string[] { "bending", "sharpening", "meaning" })]
[TestCase(new string[] { "bend", "tooth", "mint" }, "y", new string[] { "bendy", "toothy", "minty" })]
[TestCase(new string[] { "bend", "tooth", "mint" }, "ier", new string[] { "bendier", "toothier", "mintier" })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
