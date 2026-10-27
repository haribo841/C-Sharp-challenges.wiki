# 118 Shapes With N Sides

Create a function that takes a whole number as input and returns the shape with that number's amount of sides. Here are the expected outputs to get from these inputs.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/118%20Shapes%20With%20N%20Sides.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/118%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program118`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program118
{
    public static string NSidedShape(int n) => n switch
    {
        int i when i == 1 => "circle",
        int i when i == 2 => "semi-circle",
        int i when i == 3 => "triangle",
        int i when i == 4 => "square",
        int i when i == 5 => "pentagon",
        int i when i == 6 => "hexagon",
        int i when i == 7 => "heptagon",
        int i when i == 8 => "octagon",
        int i when i == 9 => "nonagon",
        int i when i == 10 => "decagon",
        _ => "none"
    };
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests118"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, "circle")]
[TestCase(2, "semi-circle")]
[TestCase(3, "triangle")]
[TestCase(4, "square")]
[TestCase(5, "pentagon")]
[TestCase(6, "hexagon")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
