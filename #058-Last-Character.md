# 058 Last Character

Create a function that takes a string (a random name). If the last character of the name is an "n", return true, otherwise return false.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/058%20Last%20Character.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/058%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program58`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program58
{
    public static bool IsLastCharacterN(string word) => word[^1] == 'n';
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests58"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("Aiden", true)]
[TestCase("Roxy", false)]
[TestCase("Bert", false)]
[TestCase("Dean", true)]
[TestCase("Ian", true)]
[TestCase("Brian", true)]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

Reference material: `Cs/#052 Last Character.txt`. Its original number may differ from the current repository number; matching was performed by exercise title and behavior.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Is the Last Character an "N"?](https://edabit.com/challenge/GAr8KkJ7eMadxBDpF)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

conditions regex strings validation

Create a function that takes a string (a random name). If the last character of the name is an "n", return `true`, otherwise return `false`.

`isLastCharacterN("Aiden") ➞ true`

`isLastCharacterN("Piet") ➞ false`

`isLastCharacterN("Bert") ➞ false`

`isLastCharacterN("Dean") ➞ true`

The function must return a boolean value ( i.e. `true` or `false`).

### Time Complexity:
Checking the last character of a string using EndsWith takes constant time _O(1)_, as it only looks at the final character without scanning the entire string. Although, manually iterating through the entire string `word` using a `foreach` loop is _O(n)_ but is also **400x** faster!
The surprising difference in benchmark results between EndsWith and ForeachLoop can be explained by the following factors:
1. **Built-In Method Overhead (**`EndsWith`**)**
* `EndsWith("n"`)` is a **high-level API** that provides additional functionality beyond just checking the last character. It supports:
  * **Culture-specific comparisons** (e.g., ignoring case or diacritical marks in certain locales).
  * Validation of the string input (e.g., ensuring it's not `null`).
  * Handling multiple characters (e.g., `"str.EndsWith("suffix")"`).
* Even though it is optimized in .NET, this added flexibility introduces some overhead, as it internally delegates to more complex logic.
2. `Foreach Loop` **Simplicity**
* The manual method is an extremely **low-level implementation** that does one specific task:
  * Iterates through the string.
  * Stores the last character and checks if it is `'n'`.
* The simplicity of this method allows it to execute **much faster** because there’s no extra overhead from built-in optimizations, cultural checks, or extended functionality.

3. **.NET Runtime Optimizations**
* For ForeachLoop, the JIT (Just-In-Time) compiler likely **inlines** the method and eliminates unnecessary computations during optimization passes.
* The loop is simple enough for the compiler to **vectorize** or optimize heavily, reducing its runtime further.

Even better option is using index operator to simply chceck the last character. It is  _O(1)_ and more than twice faster than loop approach!

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for temporary storage and the return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNVCQm4dQji8xRxNmrZ_aSSZ8FWWrMjCfqtXFkF1UfKsJb0-uadrYUx7UoDWewHpJwBT0qnnydsulflum10_bhP6dMMk1WPWrzobhf-a5ghTj9wtI4wM-LvmRuoWbEfcM34BX_EJg-GfptS-WcV3sSH=w544-h911-s-no-gm?authuser=0)

</details>
