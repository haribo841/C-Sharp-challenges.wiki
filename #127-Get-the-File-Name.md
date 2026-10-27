# 127 Get the File Name

Create a function that returns the selected filename from a path. Include the extension in your answer.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/127%20Get%20the%20File%20Name.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/127%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program127`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program127
{
    public static string GetFilename(string path)
    {
        int lastSlash=path.LastIndexOf('/');
        return lastSlash == -1 ? path : path[++lastSlash..];
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests127"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("C:/Projects/pil_tests/ascii/edabit.txt", "edabit.txt")]
[TestCase("C:/Users/johnsmith/Music/Beethoven_5.mp3", "Beethoven_5.mp3")]
[TestCase("ffprobe.exe", "ffprobe.exe")]
[TestCase("Music/Drafts/unfinished2.midi", "unfinished2.midi")]
[TestCase("C:/Users/chad/OneDrive/Desktop/Atom.lnk", "Atom.lnk")]
[TestCase("senoron/OneDrive/Desktop/DDLC-1.1.1-pc/lib/windows-i686/DDLC.exe", "DDLC.exe")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
