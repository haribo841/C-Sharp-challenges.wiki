# [Buggy Code (Part 6)](https://edabit.com/challenge/ebQDyQYgs9Hd5jo3K)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs formatting interview strings noC#equivalent

**Mubashir** wants to remove numbers from a given string!

Help him by fixing the code in the code tab to pass this challenge. Look at the examples below to get an idea of what the function should do.

`removeNumbers("mubashir1") ➞ "mubashir"`

`removeNumbers("12ma23tt") ➞ "matt"`

`removeNumbers("e1d2a3b4i5t6") ➞ "edabit"`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity is _O(n)_, iterate once over the input string of length _n_. Each `StringBuilder.Append` is amortized _O(1)_, and `ToString()` at the end copies the result (length `m ≤ n`), so total work is _Θ(n)_.

### Space Complexity:
The space complexity is also _O(n)_. `StringBuilder` grows to hold the output (≤ `n` characters) and `ToString()` allocates the final string of size `m`. Aside from a few fixed locals, no other space proportional to `n` is used.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNdgcM7cenHZD7QRF6vAoqbd7iBpjew82npvhAY0CEdHF7vy6kbWcDMo1x2J44GmGNh5ra8PboN9ZGYNRznB_FYO5yYeKVBt23TdZ0VhSOjgrWhezNm_hXLAswWHCHScjz161JvstS6buvWnjzerBA6=w592-h911-s-no-gm?authuser=0)