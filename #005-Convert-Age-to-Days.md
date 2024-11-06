# [Convert Age to Days](https://edabit.com/challenge/nkkKguC5TgWnBiMLA)
Published by [MattDESTROYER](https://edabit.com/user/qvCppNAZjAkNdBSu6)

algebra algorithms math

Create a function that takes the age in years and returns the age in days.

`CalcAge(65) ➞ 23725`

`CalcAge(0) ➞ 0`

`CalcAge(20) ➞ 7300`

Use **365 days** as the length of a year for this challenge.

Ignore leap years and days between last birthday and now.

Expect only positive integer inputs.

### Time Complexity:
The time complexity of this function is _O(1)_, which is constant time complexity.
Multiplying `age` by 365 is a single arithmetic operation, which does not depend on the input size. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires space to store the input parameter `age` and the return value (an integer). No additional space is required that would vary with the input size.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:QIcg7Tm9)