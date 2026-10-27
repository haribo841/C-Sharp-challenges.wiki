# 124 Recursion to Repeat a String n Number of Times

Create a recursive function that takes two parameters and repeats the string n number of times. The first parameter txt is the string to be repeated and the second parameter is the number of times the string is to be repeated.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/124%20Recursion%20to%20Repeat%20a%20String%20n%20Number%20of%20Times.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/124%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program124`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program124
{
    public static string Repetition(string txt, int n) => n == 0 ? "" : txt + Repetition(txt, n - 1);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests124"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("soccer", 2, "soccersoccer")]
[TestCase("ab", 3, "ababab")]
[TestCase("this", 1, "this")]
[TestCase("ciao", 4, "ciaociaociaociao")]
[TestCase("charon", 5, "charoncharoncharoncharoncharon")]
[TestCase("sa", 10, "sasasasasasasasasasa")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
