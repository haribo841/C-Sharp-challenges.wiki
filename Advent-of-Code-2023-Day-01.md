# Advent of Code 2023: Day 01

Compute calibration values from the first and last digit on each input line. Part two also recognizes written digit names and overlapping words.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Advent%20of%20Code/2023/Day%2001.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Advent%20of%20Code/2023/Test%2001.cs) | [Catalog](Home)

## Current implementation

~~~csharp
public class A2301
{
    public static int Trebuchet(string filePath)
    {
        try
        {
            int sum = 0;

            // Open the file and create a StreamReader to read it
            using StreamReader reader = new(filePath);
            string? line;

            // Read and process each line separately
            while ((line = reader.ReadLine()) != null)
            {
                int firstDigit = -1;
                int lastDigit = -1;

                foreach (char c in line)
                {
                    if (char.IsDigit(c))
                    {
                        if (firstDigit == -1)
                        {
                            firstDigit = c - '0'; // Convert character to numeric value
                            break;
                        }
                    }
                }

                for (int i = line.Length - 1; i >= 0; i--)
                {
                    if (char.IsDigit(line[i]))
                    {
                        if (lastDigit == -1)
                        {
                            lastDigit = line[i] - '0'; // Convert character to numeric value
                            break;
                        }
                    }
                }

                if (firstDigit != -1 && lastDigit != -1)
                {
                    sum += firstDigit * 10 + lastDigit;
                }
            }

            return sum;
        }
        catch (FileNotFoundException)
        {
            Console.WriteLine("File not found. Please check the file path.");
        }
        catch (Exception ex)
        {
            Console.WriteLine("An error occurred: " + ex.Message);
        }

        return 0;
    }


    public static int Trebuchet2(string filePath)
    {
        try
        {
            if (!File.Exists(filePath))
            {
                Console.WriteLine("File not found. Please check the file path.");
                return 0;
            }
            string[] wordToDigit = new string[] { "one", "two", "three", "four", "five", "six", "seven", "eight", "nine" };
            int sum = 0;
            // Look ahead without consuming a word, so "twone" retains both digits.
            string pattern = @"(?=([0-9]|one|two|three|four|five|six|seven|eight|nine))";
            int Digit(Match match)
            {
                string token = match.Groups[1].Value;
                return token.Length == 1 ? token[0] - '0' : Array.IndexOf(wordToDigit, token) + 1;
            }

            using (StreamReader reader = new(filePath))
            {
                string? line;
                while ((line = reader.ReadLine()) != null)
                {
                    MatchCollection matches = Regex.Matches(line, pattern);
                    if (matches.Count > 0)
                    {
                        sum += Digit(matches[0]) * 10 + Digit(matches[matches.Count - 1]);
                    }
                }
            }
            return sum;
        }
        catch (Exception ex)
        {
            Console.WriteLine("An error occurred: " + ex.Message);
            return 0;
        }
    }
}
~~~

## Tests

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~TestA2301"
~~~

Examples from the current fixture:

~~~csharp
[TestCase("../../../../Challenges/Advent of Code/2023/test.txt", 142)]
[TestCase("../../../../Challenges/Advent of Code/2023/input.txt", 54877)]
[TestCase("../../../../Challenges/Advent of Code/2023/test2.txt", 281)]
[TestCase("twone", 21)]
[TestCase("oneight", 18)]
[TestCase("eightwo", 82)]
~~~

The fixture uses repository input files and temporary files, not an external service.
