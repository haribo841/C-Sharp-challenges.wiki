# [Is the Last Character an "N"?](https://edabit.com/challenge/GAr8KkJ7eMadxBDpF)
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

The surprising difference in benchmark results between EndsWith and ForeachLoop can be explained by the following factors:

1. Built-In Method Overhead (EndsWith)
`EndsWith("n")` is a high-level API that provides additional functionality beyond just checking the last character. It supports:
Culture-specific comparisons (e.g., ignoring case or diacritical marks in certain locales).
Validation of the string input (e.g., ensuring it's not null).
Handling multiple characters (e.g., "str.EndsWith("suffix")").
Even though it is optimized in .NET, this added flexibility introduces some overhead, as it internally delegates to more complex logic.
2. ForeachLoop Simplicity
The ForeachLoop method is an extremely low-level implementation that does one specific task:
Iterates through the string.
Stores the last character and checks if it is 'n'.
The simplicity of this method allows it to execute much faster because there’s no extra overhead from built-in optimizations, cultural checks, or extended functionality.
3. **.NET Runtime Optimizations**
* For ForeachLoop, the JIT (Just-In-Time) compiler likely **inlines** the method and eliminates unnecessary computations during optimization passes.
* The loop is simple enough for the compiler to **vectorize** or optimize heavily, reducing its runtime further.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for temporary storage and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:YXagniya)
Manual approach:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:AhUWmm4c)