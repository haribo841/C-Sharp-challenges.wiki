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
Checking the last character of a string using EndsWith takes constant time _O(1)_, as it only looks at the final character without scanning the entire string.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for temporary storage and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:YXagniya)