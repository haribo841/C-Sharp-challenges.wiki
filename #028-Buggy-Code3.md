# [Buggy Code (Part 3)](https://edabit.com/challenge/rvyBxDpuZEgFef8dA)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs language_fundamentals noC#equivalent

Fix the code in the code tab to pass this challenge (only syntax errors). Look at the examples below to get an idea of what the function should do.

`sumArray([1, 2, 3, 4, 5]) ➞ 15`

`sumArray([-1, 0, 1]) ➞ 0`

`sumArray([0, 4, 8, 12]) ➞ 24`

READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity is _O(n)_, where _n_ is `arr.Length`.
The `for` loop iterates once over the entire array and performs a constant-time addition on each element.

### Space Complexity:
The space complexity is also _O(1)_. The method uses a fixed number of local variables (`sum`, `i`) regardless of input size. The returned string is a constant-size representation of the final integer relative to the input size, so it does not change the auxiliary space complexity.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOyEvexiAXDDhCmCpIdi9Nwh_wEhijA4k6nZsrAY6_rTi_ESu3eOVwpjRG0USvuQMnD-u3KkfMDys0TJorFOj5U9xpU8VPX_Fzd5nHLPayIa6tS7hKn6t0dSPtQGzJNY2RJbAZrcvK6f-ZlKztndq3K=w419-h911-s-no-gm?authuser=0)