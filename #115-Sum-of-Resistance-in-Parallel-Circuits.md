# 115 Sum of Resistance in Parallel Circuits

Create a function that takes an array of parallel resistance values, and calculates the total resistance of the circuit.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/115%20Sum%20of%20Resistance%20in%20Parallel%20Circuits.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/115%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program115`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program115
{
    public static double ParallelResistance(double[] arr)
    {
        double sum = 0;
        for (int i = 0; i < arr.Length; i++)
        {
             sum += 1 / arr[i];
        }
        double Resistance_Total = 1/sum;
        return Math.Round(Resistance_Total, 1);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests115"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new double[] { 6, 3 }, 2)]
[TestCase(new double[] { 6, 3, 6 }, 1.5)]
[TestCase(new double[] { 10, 10 }, 5)]
[TestCase(new double[] { 10, 20, 10 }, 4)]
[TestCase(new double[] { 60, 30, 20 }, 10)]
[TestCase(new double[] { 16, 4 }, 3.2)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
