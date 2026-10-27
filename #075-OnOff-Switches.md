# 075 OnOff Switches

Create a function that returns how many possible arrangements can come from a certain number of switches (on / off). In other words, for a given number of switches, how many different patterns of on and off can we have?

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/075%20OnOff%20Switches.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/075%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program75`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program75
{
    public static int PosCom(int n) => 1 << n;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests75"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(5, 32)]
[TestCase(4, 16)]
[TestCase(3, 8)]
[TestCase(2, 4)]
[TestCase(1, 2)]
[TestCase(6, 64)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
