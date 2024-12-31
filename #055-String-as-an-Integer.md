# [Return a String as an Integer](https://edabit.com/challenge/fERoxYvMb5QQkzBML)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals numbers strings

Create a function that takes a string and returns it as an integer.

`StringInt("6") ➞ 6`

`StringInt("1000") ➞ 1000`

`StringInt("12") ➞ 12`

All numbers will be whole.

All numbers will be positive.

### Time Complexity:
The time complexity is _O(n)_, where 𝑛 is the length of the input string. This complexity results from iterating over each character in the string exactly once to parse the number (both `int.Parse` and `Convert.ToInt32` and manual approaches).

### Space Complexity:
The space complexity is _O(1)_ because the function only uses a fixed amount of extra space (for `result`, `sign`, and `index` variables), regardless of the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:KPj4EPFz)

 Typically use of `int.Parse(txt)` or `Convert.ToInt32(txt)` internally to perform the conversion. Manually parsing the string to convert it to an integer process is essentially broken down into two parts:

1. **Checking and Handling Signs**: The function identifies whether the string represents a positive or negative number.
2. **Parsing Each Character**: It iterates over each character in the string (ignoring the sign if present), and for each valid digit character, it updates the `result` by multiplying the current result by 10 and adding the integer value of the current character.

More refined approach:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:WpsexNCk)