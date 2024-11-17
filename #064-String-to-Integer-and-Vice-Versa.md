# [String to Integer and Vice Versa](https://edabit.com/challenge/h7j7rTifpx7tBbzGC)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals strings

Write two functions:
1. `toInt()` : A function to convert a string to an integer.
2. `toStr()` : A function to convert an integer to a string.

`toInt("77") ➞ 77`

`toInt("532") ➞ 532`

`toStr(77) ➞ "77"`

`toStr(532) ➞ "532"`

Don't forget to `return` the result.

### Time Complexity:

**1.** `toInt(string str)`
* The `int.Parse()` method parses a string representation of an integer.
* Parsing involves traversing all characters in the string to compute the integer value.
* If the input string has 𝑛 characters, the complexity is: _O(n)_, where 𝑛 is the length of the string.

**2.** `toStr(int num)`
* The `ToString()` method converts an integer to its string representation.
* This involves calculating digits and creating the string representation.
* The number of digits in an integer 𝑛 is _O(log n)_, which is proportional to the length of the output string.

### Space Complexity:
**1.** `toInt(string str)`
* Parsing requires temporary storage for the input string and integer conversion.
*  _O(1)_, since no additional data structures are used beyond the input.

**2.** `toStr(int num)`
* Conversion to a string requires space proportional to the number of digits in the integer, so _O(log n)_.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:gVRouB1K)
Approach 1 for toStr():
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:8wrimiET)
Approach 2 for toStr():
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:TYdARXNh)