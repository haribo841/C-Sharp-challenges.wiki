# [Recursion: Length of a String](https://edabit.com/challenge/fqKzsrRhRMWM2TS6C)
Published by [Bjarte](https://edabit.com/user/LLMLqdu88FJrqPENo)

language_fundamentals recursion strings

Write a function that returns the length of a string. **Make your function recursive.**

`Length("apple") ➞ 5`

`Length("make") ➞ 4`

`Length("a") ➞ 1`

`Length("") ➞ 0`

### Time Complexity:
Each call to `Length` makes a recursive call with a string one character shorter than the previous call. Therefore, the function makes 𝑛 recursive calls for a string of length 𝑛. The `Substring` method is _O(n)_, but here it only operates on a single character each time, making the function essentially _O(n)_ due to recursion depth.

### Space Complexity:
Each recursive call adds a new frame to the call stack. For a string of length 𝑛, there will be 𝑛 frames on the stack before reaching the base case, so the space complexity is _O(n)_.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:fwTyihDG)