# 004 Circuit Power Calculator

Create a function that takes voltage and current and returns the calculated power.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/004%20Circuit%20Power%20Calculator.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/004%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program4`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program4
{
    public static int CircuitPower(int voltage, int current) => voltage * current;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests4"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(110, 3, 330, TestName = "{0} volts and 3 amperes should be {1} watts")]
[TestCase(230, 10, 2300, TestName = "{0} volts and 3 amperes should be {1} watts")]
[TestCase(480, 20, 9600, TestName = "{0} volts and 3 amperes should be {1} watts")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Circuit Power Calculator](https://edabit.com/challenge/L2fwjYi9YixY8kJfK)
Published by [MattDESTROYER](https://edabit.com/user/qvCppNAZjAkNdBSu6)

math numbers

Create a function that takes `voltage` and `current` and returns the calculated **power**.

`CircuitPower(230, 10) ➞ 2300`

`CircuitPower(110, 3) ➞ 330`

`CircuitPower(480, 20) ➞ 9600`

`power` is `voltage` multiplied by `current`

### Time Complexity
The time complexity of this function is _O(1)_, which is constant time complexity.
Multiplying `voltage` by `current` is a single arithmetic operation, and its execution time does not depend on the values of `voltage` or `current`. Thus, the function will always complete in constant time.

### Space Complexity
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires space to store the input parameters `voltage` and `current`, as well as the return value (an integer). No additional space is required that would vary with the size of the input.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMp3wj6FmUawSWjMYdkS74r1NakMyRBhOWft54Z70vMWxXtxf8TUh9bDKGCfse47HscRnxJF_7leyaXVP43mPm5nmpLNCN4CJ_iDZ_rKxpqPLMIm0bOv9nnn9mHA06IC0XPgisX6DaYeF6O8s94y7G9=w1493-h911-s-no-gm?authuser=4)

</details>
