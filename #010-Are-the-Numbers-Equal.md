# [Are the Numbers Equal?](https://edabit.com/challenge/oDnoAHEnAsL78sQh9)
Published by [JJCUBER](https://edabit.com/user/eEyuiHGDmjdMbfwPp)

conditions language_fundamentals logic

Create a function that takes two integers and checks if they are equal.

`IsEqual(5, 6) ➞ false`

`IsEqual(1, 1) ➞ true`

`IsEqual(36, 35) ➞ false`

### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single comparison operation (`num1 == num2`), which does not depend on the values of `num1` and `num2`. Thus, it will always complete in constant time.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameters `num1` and `num2`, as well as the return value (a boolean). No additional space is required that would vary with the input size.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:SmIFgwcP)