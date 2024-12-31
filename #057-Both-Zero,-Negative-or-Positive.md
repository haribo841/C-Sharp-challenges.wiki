# [Both Zero, Negative or Positive](https://edabit.com/challenge/hEWikweXsxQSAgLPX)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

conditions math numbers validation

Write a function that returns `true` if both numbers are:
* Smaller than `0`, OR ...
* Greater than `0`, OR ...
* Exactly `0`

Otherwise, return `false`.

`Both(6, 2) ➞ true`

`Both(0, 0) ➞ true`

`Both(-1, 2) ➞ false`

`Both(0, 2) ➞ false`

Inputs will always be two numbers.

### Time Complexity:
The time complexity is _O(1)_. The function only performs a constant number of operations (three comparisons and two logical `OR` operations), regardless of the values of `n1` and `n2`.

### Space Complexity:
The space complexity is _O(1)_. The function only uses a constant amount of space for storing the input values `n1` and `n2` and does not require additional memory that grows with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:BEMKkgA6)