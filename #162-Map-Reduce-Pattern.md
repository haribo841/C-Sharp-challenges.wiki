# 162 Map-Reduce Pattern

You will be implementing a basic case of the map-reduce pattern in programming. Given a vector stored as an array of numbers, find the magnitude of the vector. Use the standard distance formula for n-dimensional Cartesian coordinates.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/162%20Map-Reduce%20Pattern.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/162%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program162`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program162
{
    public static double Magnitude(int[] arr)// => Math.Sqrt(arr.Sum(num => num * num));
                                             //Math.Sqrt(arr.Select(num => num * num).Sum());
    {
        double squaredSum = arr
            .Select(x => Math.Pow(x, 2))
            .Sum();

        double magnitude = Math.Sqrt(squaredSum);
        return magnitude;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests162"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new int[] { 3, 4 }, 5)]
[TestCase(new int[] { 0, 0, -10 }, 10)]
[TestCase(new int[] { }, 0)]
[TestCase(new int[] { 2, 3, 6, 1, 8 }, 10.677078252031311)]
[TestCase(new int[] { 9, -9, 3 }, 13.076696830622021)]
[TestCase(new int[] { -24, 94, 4, 0, 10 }, 97.61147473529944)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
