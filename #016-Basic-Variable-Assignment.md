# [Basic Variable Assignment](https://edabit.com/challenge/vgBEkhQNCvtqtwZFZ)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs functional_programming language_fundamentals strings

A student learning C# was trying to make a function. His code should concatenate a passed string `name` with string `"Edabit"` and store it in a variable called `result`. He needs your help to fix this code.

`nameString("Mubashir") ➞ "MubashirEdabit"`

`nameString("Matt") ➞ "MattEdabit"`

`nameString("C#") ➞ "C#Edabit"`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(n)_, where 𝑛 is the length of the  input string `name`. Concatenating two strings requires creating a new string of combined length, and this operation takes time proportional to the length of `name`.

### Space Complexity:
The space complexity is also _O(n)_. The function creates a new string, `result`, with a length proportional to the length of `name`. Therefore, the space required scales linearly with the length of the input string.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:psvGpx2L)