# 037 Flip the Integer Boolean

An int boolean is the same as a normal boolean, just 1 = true and 0 = false. Make a function that returns an int boolean opposite of an int boolean given (flip the int boolean).

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/037%20Flip%20the%20Integer%20Boolean.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/037%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program37`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program37
{
    public static int FlipIntBool(int ib) => 1 ^ ib;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests37"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(1, 0)]
[TestCase(0, 1)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#030 Flip the Integer Boolean.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Flip the int Boolean](https://edabit.com/challenge/L2vdn63Hwe7geoZQj)
Published by [Someone1](https://edabit.com/user/bi7cvQ3sziZHxhXJa)

conditions language_fundamentals logic validation

An int boolean is same as a normal boolean, just 1 = `true` and 0 = `false`. Make a function that returns an int boolean opposite of an int boolean given (flip the int boolean).

`FlipIntBool(1) ➞ 0`

`FlipIntBool(0) ➞ 1`

### Time Complexity:
The time complexity of `flipIntBool` is _O(1)_, or constant time. The function performs a single subtraction operation (or XOR), which completes in constant time regardless of the input value.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameter (`ib`) and the return value (an integer). There is no additional memory allocation that scales with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMkk48ErkvMUJWRlbrO_ceFvX1h2a69QSQeUwzeMriDtTkaCoB61N_2eEJj4BBkit6Tb9LSLLGmVH89PjF6l7sp9dz4wR_rkboQk23knl9uwkdFVyD5mDuNaqbC7EWKjL9xaMd6TB1hZ3zEUUeUj-Yj=w404-h911-s-no-gm?authuser=0)

</details>
