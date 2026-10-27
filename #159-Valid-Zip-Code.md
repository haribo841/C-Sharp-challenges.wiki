# 159 Valid Zip Code

Create a function that takes two integers and checks if they are equal.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/159%20Valid%20Zip%20Code.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/159%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program159`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program159
{
    public static bool IsValid(string zip)// => zip.Length == 5 && int.TryParse(zip, out _);
    {
        if (zip.Length != 5)
            return false;

        foreach (char c in zip)
        {
            if (!Char.IsDigit(c))
                return false;
        }

        return true;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests159"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("59001", true)]
[TestCase("853a7", false)]
[TestCase("732 32", false)]
[TestCase("788876", false)]
[TestCase("a923b", false)]
[TestCase("5923!", false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
