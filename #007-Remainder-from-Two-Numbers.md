# [Return the Remainder from Two Numbers](https://edabit.com/challenge/4p5WBxogs2ENAb4Wu)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

math numbers

There is a single operator in C++, capable of providing the remainder of a division operation. Two numbers are passed as parameters. The first parameter divided by the second parameter will have a remainder, possibly zero. Return that value.

`Remainder(1, 3) ➞ 1`

`Remainder(3, 4) ➞ 3`

`Remainder(-9, 45) ➞ -9`

`Remainder(5, 5) ➞ 0`

The tests only use positive and negative integers.

Don't forget to `return` the result.

### Time Complexity
_O(1)_, which is constant time complexity.

Calculating the remainder using the modulus operator `%` is a single arithmetic operation, and its execution time does not depend on the values of `x` and `y`. Thus, the function will always complete in constant time.

### Space Complexity
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameters `x` and `y`, and the return value (an integer). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPNhvyAFFpoKxvtclDU108iJES8V12o93CxT8sCiPjLNCIQ-IPXOnk-Ef5a60qmTgenv6GwIdPw4Rl-T_LLIOnQX8VDx9CeBxyjeocdedk5wDo7BOd35b6Zmdiw4ssgJrin0XrAEyD5IyXh_ynlZz-o=w1560-h782-s-no-gm?authuser=4)