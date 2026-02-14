# [Is the String Empty?](https://edabit.com/challenge/eTB4wZCdAykJ6n9pQ)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

language_fundamentals strings validation

Create a function that returns `true` if a string is empty and `false` otherwise.

`isEmpty("") ➞ true`

`isEmpty(" ") ➞ false`

`isEmpty("a") ➞ false`

A string containing only whitespaces `" "` does **not** count as empty.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. Checking the length of a string (`str.Length == 0`) is a constant-time operation, as the length property is stored and accessed in _O(1)_ time. Not using `Length`, mean manual iterating and this makes _O(n)_, unless we are using `IsNullOrEmpty`.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not require additional space that grows with input size; it only uses a constant amount of space for the parameters and return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPiTLWXGNJLjFHR0l6xS80xU4XSS7LUaBZOiENrFD3GTYKyEUU3usMlDookgQldO2ta5uFOKo4mBKYKRHx9HwsGv5bB0GwLrThBfYIf61boAqqg7dNmb4WZw6zQT7urldtPqsmzwdKKveXvfpTB9nGT=w482-h911-s-no-gm?authuser=0)