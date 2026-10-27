# 100 Instances of a Character in a String

Create a function that takes a character and a string as arguments and returns the number of times the character is found in the string.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/100%20Instances%20of%20a%20Character%20in%20a%20String.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/100%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program100`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program100
{
    public static int CharCount(char myChar, string str) => str.Count(c => c == myChar);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests100"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase('a', "edabit", 1)]
[TestCase('b', "big fat bubble", 4)]
[TestCase('c', "Chamber of secrets", 1)]
[TestCase('f', "frank and his friends have offered five foxes for sale", 7)]
[TestCase('x', "edabit", 0)]
[TestCase('a', "Adam and Eve bit the apple and found a snake", 6)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
