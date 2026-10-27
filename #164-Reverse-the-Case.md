# 164 Reverse the Case

Given a string, create a function to reverse the case. All lower-cased letters should be upper-cased, and vice versa.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/2%20Medium/164%20Reverse%20the%20Case.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/2%20Medium/164%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program164`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program164
{
    public static string ReverseCase(string str)
    {
        StringBuilder result = new StringBuilder();
        foreach (char c in str)
        {
            if (char.IsLetter(c) && c == char.ToLower(c)) result.Append(char.ToUpper(c));
            else if (char.IsLetter(c) && c == char.ToUpper(c)) result.Append(char.ToLower(c));
            else result.Append(c);
        }
        return result.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests164"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Happy Birthday", "hAPPY bIRTHDAY")]
[TestCase("MANY THANKS", "many thanks")]
[TestCase("sPoNtAnEoUs", "SpOnTaNeOuS")]
[TestCase("eXCELLENT, yOuR mAJESTY", "Excellent, YoUr Majesty")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
