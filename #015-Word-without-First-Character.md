# [Word without First Character](https://edabit.com/challenge/TSnCTC6QiW4m5wCjj)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

formatting language_fundamentals strings noC#substitute

Create a function that takes a word and returns the new word without including the first character.

`newWord("apple") ➞ "pple"`

`newWord("cherry") ➞ "herry"`

`newWord("plum") ➞ "lum"`

The input is always a valid word.

### Time Complexity:
The time complexity of the `NewWord` function is  _O(n)_.
Substring must copy the _n−1_ characters into a new string, so runtime grows linearly with the input length.

### Space Complexity:
The space complexity is also _O(n)_.
A new string of length _n−1_ is allocated (roughly _(n−1)×2_ bytes for UTF-16 chars plus the string object overhead), so extra memory usage is linear in the input length.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMfi0LfQTkwX3FKHsXSUPEx6etXJNazH5KQvWJNNgGPOG4kGh9luJXT_mY_KFYpjz-zV7PXHdYx2r3H8rdXBny-wmnlFK6RTW2-LSQtCAYS7AfTqmg7LlCRG0oF918PUUC3dAjNHE7Oovwz84H3YbKC=w489-h911-s-no-gm?authuser=0)


Method | Mean time (approx.) | Allocations | Bytes allocated | Relative performance | Notes
-- | -- | -- | -- | -- | --
Substring(1) | ~5 ns | 1 | 32–40 B | Fastest (rank 1) | Clear intent, optimal for this task
Range slice str[1..] | ~5 ns | 1 | 32–40 B | Fastest (rank 1) | Same performance as Substring
new string(str.AsSpan(1)) | ~6–7 ns | 1 | 32–40 B | Slightly slower | Extra span handling overhead
Skip(1).ToArray() | ~55–110 ns | 2 | 152–288 B | Slowest by far | LINQ iterator + extra copy/allocation


