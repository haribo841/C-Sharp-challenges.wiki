# [Less Than 100?](https://edabit.com/challenge/3ZwEJFANGaSpqnzrs)
Published by [Sover David](https://edabit.com/user/az4cHcNAEbzZwEdpR)

language_fundamentals math validation

Given two numbers, return `true` if the sum of both numbers is less than 100. Otherwise return `false`.

`lessThan100(22, 15) ➞ true`
`// 22 + 15 = 37`

`lessThan100(83, 34) ➞ false`
`// 83 + 34 = 117`

`lessThan100(3, 77) ➞ true`

### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single arithmetic operation (addition) and a comparison operation (`a + b < 100`). These are simple operations that do not depend on the values of `a` and `b`, so the function will always complete in constant time.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameters `a` and `b` and the return value (a boolean). No additional space is required that would vary with the input size.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:FKeDILej)