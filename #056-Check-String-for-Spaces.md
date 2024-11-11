# [Check String for Spaces](https://edabit.com/challenge/RhjB3ckgMXiW5xdTB)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

strings validation

Create a function that returns `true` if a string contains any spaces.

`HasSpaces("hello") ➞ false`

`HasSpaces("hello, world") ➞ true`

`HasSpaces(" ") ➞ true`

`HasSpaces("") ➞ false`

`HasSpaces(",./!@#") ➞ false`

An empty string does not contain any spaces.

Try doing this without RegEx.

### Time Complexity:
The time complexity is _O(n)_, where 𝑛 is the length of the string `str`. In the worst case, the function may need to check every character (e.g., if there are no spaces). In the best case (if the first character is a space), it returns immediately.

### Space Complexity:
The space complexity is _O(1)_ because the function only uses a fixed amount of space for a few variables, regardless of the length of the input string.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:3J8FRqG3)