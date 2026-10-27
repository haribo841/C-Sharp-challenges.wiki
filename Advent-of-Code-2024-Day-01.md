# Advent of Code 2024: Day 01

Process the two location lists. Part one compares their sorted values; part two computes the similarity score from matching values.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Advent%20of%20Code/2024/Day%2001.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Advent%20of%20Code/2024/Test%2001.cs) | [Catalog](Home)

## Current implementation

~~~csharp
public class A2401
{
    public static int DayOne(string filePath)
    {
        try
        {
            List<int> leftList = new();
            List<int> rightList = new();
            // Open the file and create a StreamReader to read it
            using StreamReader reader = new(filePath);
            string? line;
            int leftNumber, rightNumber;
            int totalDistance = 0;
            // Read and process each line separately
            while ((line = reader.ReadLine()) != null)
            {
                // Split each line by space
                string[] lines = line.Split("   ");
                // Convert and add to lists
                leftNumber = int.Parse(lines[0]);
                leftList.Add(leftNumber);
                rightNumber = int.Parse(lines[1]);
                rightList.Add(rightNumber);
            }
            while (leftList.Count > 0)
            {
                //Find the smallest
                leftNumber = leftList.Min();
                rightNumber = rightList.Min();
                //Compare
                if (leftNumber < rightNumber)
                {
                    totalDistance += rightNumber - leftNumber;
                }
                else
                {
                    totalDistance += leftNumber - rightNumber;
                }
                leftList.Remove(leftList.Min());
                rightList.Remove(rightList.Min());
            }
            return totalDistance;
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
    /*--- Part Two ---
    Your analysis only confirmed what everyone feared: the two lists of location IDs are indeed very different.

    Or are they?

    The Historians can't agree on which group made the mistakes or how to read most of the Chief's handwriting, but in the commotion you notice an interesting detail: a lot of location IDs appear in both lists! Maybe the other numbers aren't location IDs at all but rather misinterpreted handwriting.

    This time, you'll need to figure out exactly how often each number from the left list appears in the right list. Calculate a total similarity score by adding up each number in the left list after multiplying it by the number of times that number appears in the right list.

    Here are the same example lists again:

    3   4
    4   3
    2   5
    1   3
    3   9
    3   3
    For these example lists, here is the process of finding the similarity score:

    The first number in the left list is 3. It appears in the right list three times, so the similarity score increases by 3 * 3 = 9.
    The second number in the left list is 4. It appears in the right list once, so the similarity score increases by 4 * 1 = 4.
    The third number in the left list is 2. It does not appear in the right list, so the similarity score does not increase (2 * 0 = 0).
    The fourth number, 1, also does not appear in the right list.
    The fifth number, 3, appears in the right list three times; the similarity score increases by 9.
    The last number, 3, appears in the right list three times; the similarity score again increases by 9.
    So, for these example lists, the similarity score at the end of this process is 31 (9 + 4 + 0 + 0 + 9 + 9).

    Once again consider your left and right lists. What is their similarity score?
    */
    public static int DayOnePartTwo(string filePath)
    {
        try
        {
            List<int> leftList = new();
            List<int> rightList = new();
            // Open the file and create a StreamReader to read it
            using StreamReader reader = new(filePath);
            string? line;
            int leftNumber, rightNumber;
            int score = 0;
            int totalSum = 0;
            // Read and process each line separately
            while ((line = reader.ReadLine()) != null)
            {
                // Split each line by space
                string[] lines = line.Split("   ");
                // Convert and add to lists
                leftNumber = int.Parse(lines[0]);
                leftList.Add(leftNumber);
                rightNumber = int.Parse(lines[1]);
                rightList.Add(rightNumber);
            }
            while (leftList.Count > 0)
            {
                leftNumber = leftList[0];
                score = leftNumber * rightList.Where(x => x == leftNumber).Count();
                totalSum += score;
                leftList.RemoveAt(0);
            }
            return totalSum;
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
}
~~~

## Tests

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~TestA2401"
~~~

Examples from the current fixture:

~~~csharp
[TestCase("../../../../Challenges/Advent of Code/2024/test.txt", 11)]
[TestCase("../../../../Challenges/Advent of Code/2024/input.txt", 1882714)]
[TestCase("../../../../Challenges/Advent of Code/2024/test.txt", 31)]
[TestCase("../../../../Challenges/Advent of Code/2024/input.txt", 19437052)]
~~~

The fixture uses repository input files and temporary files, not an external service.
