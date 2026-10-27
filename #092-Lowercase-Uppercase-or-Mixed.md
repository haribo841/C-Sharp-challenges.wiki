# 092 Lowercase, Uppercase or Mixed

Create a function which returns "upper" if all the letters in a word are uppercase, "lower" if lowercase and "mixed" for any mix of the two.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/092%20Lowercase%2C%20Uppercase%20or%20Mixed.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/092%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program92`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program92
{
    public static string GetCase(string str)
    {
        bool hasUppercase = false;
        bool hasLowercase = false;
        foreach (char c in str)
        {
            if (char.IsLetter(c))
            {
                if (char.IsUpper(c)) hasUppercase = true;
                else hasLowercase = true;
            }
        }
        return hasUppercase && hasLowercase ? "mixed" : hasUppercase ? "upper" : "lower";
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests92"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("whisper...", "lower")]
[TestCase("SHOUT!", "upper")]
[TestCase("Indoor Voice", "mixed")]
[TestCase("324324Indoor66453546Voice434", "mixed")]
[TestCase("!!!!SHOUT!!!!", "upper")]
[TestCase("......313whisper2131232...", "lower")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
