# [Is the Number Less than or Equal to Zero?](https://edabit.com/challenge/7KFAJSSp3pmE8bHhK)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

conditions language_fundamentals validation

Create a function that takes a number as its only argument and returns `true` if it's less than or equal to zero, otherwise return `false`.

`lessThanOrEqualToZero(5) ➞ false`

`lessThanOrEqualToZero(0) ➞ true`

`lessThanOrEqualToZero(-2) ➞ true`

Don't forget to `return` the result.


### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single comparison operation (`a <= 0`), which does not depend on the value of `a`. Thus, it will always complete in constant time.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameter `a` and the return value (a boolean). No additional space is required that would vary with the input size.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:Or8xEokm)