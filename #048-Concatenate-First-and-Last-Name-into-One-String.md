# [Concatenate First and Last Name into One String](https://edabit.com/challenge/M3mkWXeX4YDun8R2r)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

formatting language_fundamentals strings

Given two strings, `firstName` and `lastName`, return a single string in the format "last, first".

`ConcatName("First", "Last") ➞ "Last, First"`

`ConcatName("John", "Doe") ➞ "Doe, John"`

`ConcatName("Mary", "Jane") ➞ "Jane, Mary"`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(n+m)_. Let 𝑛 be the length of `firstName` and 𝑚 the length of `lastName`.
String concatenation in C# creates a new string, which requires copying the characters from `lastName`, `", "`, and `firstName` into the new string.
Therefore, the time complexity is  _O(n+m)_ as it depends on the length of the input strings.

### Space Complexity:
The time complexity of this function is _O(n+m)_. Only a single integer value is stored, with no additional data structures required.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczM09psONBR1oli-X6mV1tzm1Vmw4mXHtYF3Vba4JOmlU8mUZm8x_DThdjB0WR1Yd8M6Gsmq2nAAHXGCa_4bfuHyO6-3joXpIKbjmi_8L3bsAhmpRtAX59FSi5oIkufERYOo5AZv1JEOS7QjsLFsIdQl=w377-h911-s-no-gm?authuser=0)