# 096 Word Count

Create a function that takes a string and returns the word count. The string will be a sentence.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/096%20Word%20Count.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/096%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program96`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program96
{
    public static int CountWords(string str) => str.Split(new[] { ' ', '\t', '\n', '\r' }, StringSplitOptions.RemoveEmptyEntries).Length;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests96"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("It's high noon", 3)]
[TestCase("Is this easy mode", 4)]
[TestCase("What an easy task, right", 5)]
[TestCase("This is a test", 4)]
[TestCase("Just an example here move along", 6)]
[TestCase("How are you today?", 4)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
