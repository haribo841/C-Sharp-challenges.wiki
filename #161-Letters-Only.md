# 161 Letters Only

Write a function that removes any non-letters from a string, returning a well-known film title.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/1%20Easy/161%20Letters%20Only.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/1%20Easy/161%20Tests.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program161`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public class Program161
{
    public static string LettersOnly(string str)// => Regex.Replace(str, "[\\W\\d_]", "");
                                                //=> new string (str.Where(char.IsLetter).ToArray());
                                                //=> Regex.Replace(str, "[^a-zA-Z]", "");
    {
        int c = 0;
        char[] b = new char[str.Length]; // Changed Char to char for consistency
        char[] a = new char[26] { 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z' };

        for (int i = 0; i < str.Length; i++)
        {
            for (int j = 0; j < a.Length; j++)
            {
                if (char.ToLower(str[i]) == a[j] || char.ToUpper(str[i]) == a[j]) // Compare lower and upper case
                {
                    b[c] = str[i]; // Assign directly to the array
                    c++;
                }
            }
        }
        Array.Resize(ref b, c); // Resize the array to actual length
        return new string(b);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests161"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(",1|2)\")A^1<[_)?^\"]l[a`3+%!d@8-0_0d.*}i@&n?=", "Aladdin")]
[TestCase("^U)6$22>8p).", "Up")]
[TestCase("I5n!449+c@e*}@@1]p{2@`,~t:i0o%n<3%8", "Inception")]
[TestCase("!)\"P[s9)\"69}yc3+?1]+33>3ho", "Psycho")]
[TestCase(":~;G{o}o{+524<df~:>}e24{l8:_l]a:?@]%s7", "Goodfellas")]
[TestCase("&&S~]@8>1-0!h#r),80<_>!}|e>_k:", "Shrek")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.
