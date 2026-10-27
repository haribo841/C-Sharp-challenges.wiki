# 102 Smallest and Biggest Numbers

Create a function that takes an array of numbers and return both the minimum and maximum numbers, in that order.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/102%20Smallest%20and%20Biggest%20Numbers%20.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/102%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program102`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program102
{
    public static double[] FindMinMax(double[] values)
    {
        if (values.Length == 0)
        {
            // Handle the case of an empty array
            return new double[] { double.NaN, double.NaN };
        }
        double minValue = values[0];
        double maxValue = values[0];
        for (int i = 1; i < values.Length; i++)
        {
            if (values[i] < minValue) minValue = values[i];
            else if (values[i] > maxValue) maxValue = values[i];
        }

        return new double[] { minValue, maxValue };
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests102"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new double[] { 14, 35, 6, 1, 34, 54 }, new double[] { 1, 54 })]
[TestCase(new double[] { 1.346, 1.6532, 1.8734, 1.8723 }, new double[] { 1.346, 1.8734 })]
[TestCase(new double[] { 0.432, 0.874, 0.523, 0.984, 0.327, 0.2345 }, new double[] { 0.2345, 0.984 })]
[TestCase(new double[] { 13, 72, 98, 43, 24, 65, 31 }, new double[] { 13, 98 })]
[TestCase(new double[] { -54, -23, -54, -21 }, new double[] { -54, -21 })]
[TestCase(new double[] { -0.473, -0.6834, -0.1287, 0.5632 }, new double[] { -0.6834, 0.5632 })]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
