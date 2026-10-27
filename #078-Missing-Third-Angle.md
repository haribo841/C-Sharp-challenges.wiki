# 078 Missing Third Angle

You are given 2 out of 3 angles in a triangle, in degrees. Write a function that classifies the missing angle as either "acute", "right", or "obtuse" based on its degrees. An acute angle is less than 90 degrees. A right angle is exactly 90 degrees. An obtuse angle is greater than 90 degrees (but less than 180 degrees). For example: MissingAngle(11, 20) should return "obtuse", since the missing angle would be 149 degrees, which makes it obtuse.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/078%20Missing%20Third%20Angle.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/078%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program78`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program78
{
    public static string MissingAngle(int angle1, int angle2)
    {
        int missing = 180 - (angle1 + angle2);
        if (missing < 90)
            return "acute";
        if (missing > 90)
            return "obtuse";
        return "right";
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests78"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(27, 59, "obtuse")]
[TestCase(135, 11, "acute")]
[TestCase(45, 45, "right")]
[TestCase(45, 15, "obtuse")]
[TestCase(31, 100, "acute")]
[TestCase(35, 55, "right")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
