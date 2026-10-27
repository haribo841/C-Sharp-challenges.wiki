# 160 Remove Every Vowel from a String

Create a function that takes a string and returns a new string with all vowels removed.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/160%20Remove%20Every%20Vowel%20from%20a%20String.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/160%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program160`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program160
{
    public static string RemoveVowels(string str)// => Regex.Replace(str, "[aeiouAEIOU]", "");
    {
        // Create a variable to store the result
        string result = "";

        foreach (char c in str)
        {
            // Check if the character is not a vowel
            if (!"aeiouAEIOU".Contains(c))
            {
                // Append the character to the result string
                result += c;
            }
        }

        return result;
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests160"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("If Obama resigns from office NOW, thereby doing a great service to the country�I will give him free lifetime golf at any one of my courses!", "f bm rsgns frm ffc NW, thrby dng  grt srvc t th cntry� wll gv hm fr lftm glf t ny n f my crss!")]
[TestCase("This election is a total sham and a travesty. We are not a democracy!", "Ths lctn s  ttl shm nd  trvsty. W r nt  dmcrcy!")]
[TestCase("I have never seen a thin person drinking Diet Coke.", " hv nvr sn  thn prsn drnkng Dt Ck.")]
[TestCase("Everybody wants me to talk about Robert Pattinson and not Brian Williams�I guess people just don�t care about Brian!", "vrybdy wnts m t tlk bt Rbrt Pttnsn nd nt Brn Wllms� gss ppl jst dn�t cr bt Brn!")]
[TestCase("Katy, what the hell were you thinking when you married loser Russell Brand. There is a guy who has got nothing going, a waste!", "Kty, wht th hll wr y thnkng whn y mrrd lsr Rssll Brnd. Thr s  gy wh hs gt nthng gng,  wst!")]
[TestCase("Windmills are the greatest threat in the US to both bald and golden eagles. Media claims fictional �global warming� is worse.", "Wndmlls r th grtst thrt n th S t bth bld nd gldn gls. Md clms fctnl �glbl wrmng� s wrs.")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
