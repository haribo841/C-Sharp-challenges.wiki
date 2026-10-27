# 145 Retrieve the Subreddit

Create a function to extract the name of the subreddit from its URL.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/145%20Retrieve%20the%20Subreddit.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/145%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program145`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program145
{
    public static string SubReddit(string link) => new Uri(link).Segments[2].TrimEnd('/');

}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests145"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("https://www.reddit.com/r/relationships/", "relationships")]
[TestCase("https://www.reddit.com/r/mildlyinteresting/", "mildlyinteresting")]
[TestCase("https://www.reddit.com/r/funny/", "funny")]
[TestCase("https://www.reddit.com/r/CrappyDesign/", "CrappyDesign")]
[TestCase("https://www.reddit.com/r/confession/", "confession")]
[TestCase("https://www.reddit.com/r/AskMen/", "AskMen")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
