# 106 Hamming Distance

Create a function that computes the hamming distance between two strings.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/106%20Hamming%20Distance.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/106%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program106`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program106
{
    public static int HammingDistance(string str1, string str2)
    {
        if (str1.Length != str2.Length) throw new ArgumentException("Input strings must have the same length.");
        int distance = 0;
        for (int i = 0; i < str1.Length; i++)
        {
            if (str1[i] != str2[i]) distance++;
        }
        return distance;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test106"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("abcde", "bcdef", 5)]
[TestCase("abcde", "abcde", 0)]
[TestCase("strong", "strung", 1)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
