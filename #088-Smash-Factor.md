# 088 Smash Factor

Smash factor is a term in golf that relates to the amount of energy transferred from the club head to the golf ball. The formula for calculating smash factor is ball speed divided by club speed. Create a function that takes ball speed a and club speed b as arguments and returns the smash factor to the nearest hundredth.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/088%20Smash%20Factor.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/088%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program88`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program88
{
    public static double SmashFactor(double a, double b) => Math.Round(a / b, 2);
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests88"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(139.4, 93.8, 1.49)]
[TestCase(181.2, 124.5, 1.46)]
[TestCase(154.7, 104.3, 1.48)]
[TestCase(218.1, 278.3, 0.78)]
[TestCase(171.4, 171.6, 1.0)]
[TestCase(218.0, 162.2, 1.34)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
