# [Buggy Code](https://edabit.com/challenge/9p6Lfwu8tYazvaHGe)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs language_fundamentals noC#equivalent

The challenge is to try and fix this buggy code, given the inputs `true` and `false`. See the examples below for the expected output.

`has_bugs(true) ➞ "sad days"`

`has_bugs(false) ➞ "it's a good day"`

Don't overthink this challenge (look at the syntax and correct it).

### Time Complexity:
The space complexity is _O(1)_. The function does a single boolean check and returns one of two constant results. No loops or recursion, so best/worst/average are constant.

### Space Complexity:
The space complexity is also _O(1)_. No allocations or data structures proportional to input size. (The returned strings are compile-time interned literals, so they don’t incur per-call heap allocation; even if they did, their size is constant.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMPuQ4q6TV-0bojhn3JYGudPJNylaolanwvlRd_UTjmRWtJvnOP8ORSkKHtLMTMKbGgB0H6MItO-l34uE9Z1TK1Z3yPUhnukom-kMnzUa9_WHPYLSXty1StIi9cA6DbP3Vjawgh4Jlj8AcnJQWD-DJS=w754-h911-s-no-gm?authuser=0)