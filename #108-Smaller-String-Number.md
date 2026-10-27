# 108 Smaller String Number

Create a function that returns the smaller number.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/108%20Smaller%20String%20Number.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/108%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program108`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program108
{
    public static string SmallerNum(string n1, string n2)
    {
        if (n1.Length < n2.Length) return n1;
        else if (n2.Length < n1.Length) return n2;
        else
        {
            for (int i = 0; i < n1.Length; i++)
            {
                if (n1[i] < n2[i]) return n1;
                else if (n2[i] < n1[i]) return n2;
            }
            return n1;  // They are equal
        }
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests108"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("21", "44", "21")]
[TestCase("153", "367", "153")]
[TestCase("1500", "16", "16")]
[TestCase("100", "23", "23")]
[TestCase("1500", "1", "1")]
[TestCase("5", "5", "5")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
