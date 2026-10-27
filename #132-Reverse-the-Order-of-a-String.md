# 132 Reverse the Order of a String

Create a function that takes a string as its argument and returns the string in reversed order.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/132%20Reverse%20the%20Order%20of%20a%20String.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/132%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program132`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program132
{
    public static string Reverse(string str)
    {
        StringBuilder reversed = new(str.Length);
        for (int i = str.Length - 1; i >= 0; i--)
        {
            reversed.Append(str[i]);
        }
        return reversed.ToString();
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests132"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Think different.", ".tnereffid knihT")]
[TestCase("It doesn�t make sense to hire smart people and tell them what to do; we hire smart people so they can tell us what to do.", ".od ot tahw su llet nac yeht os elpoep trams erih ew ;od ot tahw meht llet dna elpoep trams erih ot esnes ekam t�nseod tI")]
[TestCase("Innovation is the ability to see change as an opportunity - not a threat", "taerht a ton - ytinutroppo na sa egnahc ees ot ytiliba eht si noitavonnI")]
[TestCase("Everything is based on a simple rule: Quality is the best business plan.", ".nalp ssenisub tseb eht si ytilauQ :elur elpmis a no desab si gnihtyrevE")]
[TestCase("The people who are crazy enough to think they can change the world are the ones who do.", ".od ohw seno eht era dlrow eht egnahc nac yeht kniht ot hguone yzarc era ohw elpoep ehT")]
[TestCase("Don�t let the noise of others� opinions drown out your own inner voice.", ".eciov renni nwo ruoy tuo nword snoinipo �srehto fo esion eht tel t�noD")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
