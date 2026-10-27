# 054 Drinks Allowed

A bartender is writing a simple program to determine whether he should serve drinks to someone. He only serves drinks to people 18 and older and when he's not on break. Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/054%20Drinks%20Allowed.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/054%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program54`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program54
{
    public static bool ShouldServeDrinks(int age, bool on_break) => !on_break && age >= 18;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests54"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(17, true, false)]
[TestCase(30, true, false)]
[TestCase(24, false, true)]
[TestCase(18, false, true)]
[TestCase(16, false, false)]
[TestCase(18, true, false)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#048 Drinks Allowed.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Drinks Allowed?](https://edabit.com/challenge/bzsF34gPLKKD7q7wi)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

conditions language_fundamentals logic validation

A bartender is writing a simple program to determine whether he should serve drinks to someone. He only serves drinks to people **18 and older** and when **he's not on break**.

Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.

`ShouldServeDrinks(17, true) ➞ false`

`ShouldServeDrinks(19, false) ➞ true`

`ShouldServeDrinks(30, true) ➞ false`

Return `true` or `false`.

Some countries have a slightly higher drinking age, but for the purposes of this challenge, it will be **18**.

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a constant number of operations (comparison and logical AND).

### Space Complexity:
The time complexity of this function is _O(1)_. The function only uses a constant amount of space for the parameters `age` and `on_break` and the return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOv3cA4UswoJQ1m2osj69HnR5DrOIZ1gS0qvFStysdhkT-CocyKYq_-DGkfkJeZn8aRbFqZykKcHkzbWwhO4dyBFb0pOw451tsh45RV_vCZ559A1HqhO5yCtMcj4ndP0m1fEtb7gUo0O43aegqbfN5W=w413-h911-s-no-gm?authuser=0)

</details>
