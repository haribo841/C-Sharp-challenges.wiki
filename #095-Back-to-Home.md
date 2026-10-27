# 095 Back to Home

You have started your journey from home. Given a string of directions (N=North, W=West, S=South, E=East), you will walk for one minute in each direction. Determine whether a set of directions will lead you back to the starting position or not.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/095%20Back%20to%20Home.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/095%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program95`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program95
{
    public static bool BackToHome(string d)
    {
        int x = 0;
        int y = 0;
        foreach (char direction in d)
        {
            (int dx, int dy) = direction switch
            {
                'N' => (0, 1),
                'S' => (0, -1),
                'E' => (1, 0),
                'W' => (-1, 0),
                _ => (0, 0) // Handle invalid directions
            };
            x += dx;
            y += dy;
        }
        return x == 0 && y == 0;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests95"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("NNNN", false)]
[TestCase("NENESSWW", true)]
[TestCase("NEESSW", false)]
[TestCase("EEWE", false)]
[TestCase("NNSSEEEWWWEW", true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
