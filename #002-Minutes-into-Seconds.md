# 002 Minutes into Seconds

Write a function that takes an integer minutes and converts it to seconds.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/002%20Minutes%20into%20Seconds.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/002%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program2`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program2
{
    public static int Convert(int minutes) => minutes * 60;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests2"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase(6, 360, TestName = "{0} minutes should be converted to {1} seconds")]
[TestCase(4, 240, TestName = "{0} minutes should be converted to {1} seconds")]
[TestCase(8, 480, TestName = "{0} minutes should be converted to {1} seconds")]
[TestCase(60, 3600, TestName = "{0} minutes should be converted to {1} seconds")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Convert Minutes into Seconds](https://edabit.com/challenge/bizjGL4wyd8PwR4Ke)
Published by [bangyen](https://edabit.com/user/yv7c4H2jimSKHEjtG)

language_fundamentals math numbers

Write a function that takes an integer `minutes` and converts it to seconds.

`convert(5) ➞ 300`

`convert(3) ➞ 180`

`convert(2) ➞ 120`

Don't forget to `return` the result.


### Time Complexity
The time complexity of this function is _O(1)_, which is constant time complexity.
Multiplying `minutes` by 60 is a single arithmetic operation that does not depend on the size of the input. Therefore, it always completes in constant time.

### Space Complexity
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires space to store the input parameter `minutes` and the return value (an integer), both of which take a fixed amount of space. It doesn’t use any additional space that would grow with the size of the input.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMQts8i0_pzdWEX8DDKz-MJIs-IVUPHmQ3zNj9Y2emyH0hJyy_gM1nqXrhuvZat9gFrz2irhvkOTl5H9BUXYiUZhjXLNFVS61e_uLU53GSwJ9f4tCfMGeNaUiyrcQMn-DuTO-nl50uqK-oeXA7uf2ny=w1560-h782-s-no-gm?authuser=4)

Multiplying int by 60 can overflow if `minutes `is large. The safe range for `int `inputs is `-35791394 .. 35791394` because `int.MaxValue / 60 == 35791394`.

</details>


