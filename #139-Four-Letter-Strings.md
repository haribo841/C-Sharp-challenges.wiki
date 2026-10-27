# 139 Four Letter Strings

Create a function that takes an array of strings and returns the words that are exactly four letters.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/139%20Four%20Letter%20Strings.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/139%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program139`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program139
{
    public static string[] IsFourLetters(string[] arr)
    {
        string[] result = Array.Empty<string>(); // Initialize an empty array to store results
        for (int i = 0; i < arr.Length; i++)
        {
            if (arr[i].Length == 4)
            {
                Array.Resize(ref result, result.Length + 1); // Resize the result array
                result[^1] = arr[i]; // Add the four-letter word to the result array
            }
        }
        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test139"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new string[] { "Ryan", "Kieran", "Jason", "Matt" }, new string[] { "Ryan", "Matt" })]
[TestCase(new string[] { "Tomato", "Potato", "Pair" }, new string[] { "Pair" })]
[TestCase(new string[] { "Kangaroo", "Bear", "Fox" }, new string[] { "Bear" })]
[TestCase(new string[] { "Red", "Blue", "Green", "Pink" }, new string[] { "Blue", "Pink" })]
[TestCase(new string[] { "is", "up", "two", "elephant" }, new string[] { })]
[TestCase(new string[] { "jazz", "quiz", "jump" }, new string[] { "jazz", "quiz", "jump" })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
