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

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMCljt-rZj4LK0rvPlgTYNimtXXxJwDQFDXjk88sjr_qrOZK1GVPtx0IoYJESrau5dS8A0ZCUwUhLnvFVw7Fy912GMM2B3ruvxrvLBw3SJ92wnPZ8mMPYhTF-EFChsA0ZqOu_uxgzUIs8Ij8TrETzjI=w1560-h782-s-no-gm?authuser=4)