# 117 Burrrrrrrp

Create a function that returns the string "Burp" with the amount of "r's" determined by the input parameters of the function.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/117%20Burrrrrrrp.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/117%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program117`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program117
{
    public static string LongBurp(int b) => "Bu" + new string('r', b) + "p";
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests117"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(3, "Burrrp")]
[TestCase(5, "Burrrrrp")]
[TestCase(9, "Burrrrrrrrrp")]
[TestCase(10, "Burrrrrrrrrrp")]
[TestCase(13, "Burrrrrrrrrrrrrp")]
[TestCase(18, "Burrrrrrrrrrrrrrrrrrp")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
