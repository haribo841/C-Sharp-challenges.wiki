# 080 Sum of Resistance in Series Circuits

When resistors are connected together in series, the same current passes through each resistor in the chain and the total resistance, RT, of the circuit must be equal to the sum of all the individual resistors added together. That is: RT = R1 + R2 + R3 ... Create a function that takes an array of values resistance that are connected in series, and calculates the total resistance of the circuit in ohms. The ohm is the standard unit of electrical resistance in the International System of Units ( SI ).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/080%20Sum%20of%20Resistance%20in%20Series%20Circuits.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/080%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program80`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program80
{
    public static string SeriesResistance(double[] arr)
    {
        double totalResistance = 0;
        foreach (double resistance in arr)
        {
            totalResistance += resistance;
        }
        return Math.Abs(totalResistance - 1.0) < 1e-9
            ? "1 ohm"
            : totalResistance < 1.0
                ? totalResistance.ToString("F1", CultureInfo.InvariantCulture) + " ohm"
                : totalResistance == Math.Floor(totalResistance)
                                ? totalResistance.ToString("F0", CultureInfo.InvariantCulture) + " ohms"
                                : totalResistance.ToString("F1", CultureInfo.InvariantCulture) + " ohms";
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests80"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(new double[] { 1, 5, 6, 3 }, "15 ohms")]
[TestCase(new double[] { 0.2, 0.3, 0.4 }, "0.9 ohm")]
[TestCase(new double[] { 10, 12, 1, 10 }, "33 ohms")]
[TestCase(new double[] { 10, 13, 3.8, 20, 10 }, "56.8 ohms")]
[TestCase(new double[] { 0.5, 0.5 }, "1 ohm")]
[TestCase(new double[] { 16, 30, 22.8, 4 }, "72.8 ohms")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
