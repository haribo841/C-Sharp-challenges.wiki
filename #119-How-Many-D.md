# 119 How Many D

Create a function that counts how many D's are in a sentence.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/119%20How%20Many%20D.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/119%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program119`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program119
{
    public static int CountDs(string str)
    {
        int count = 0;
        foreach (char c in str) { if (c is 'D' or 'd') count++; }
        return count;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests119"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("My friend Dylan got distracted at school", 4)]
[TestCase("Debris was scattered all over the place.", 2)]
[TestCase("The rodents hibernated in their den.", 3)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
