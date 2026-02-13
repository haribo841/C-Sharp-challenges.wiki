# [Is it Time for Milk and Cookies?](https://edabit.com/challenge/BZYLkZCACxhm5JX4b)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

dates validation

Christmas Eve is almost upon us, so naturally we need to prepare some milk and cookies for Santa! Create a function that accepts a year, month and day as integers and returns `true` if it's Christmas Eve (December 24th) and `false` otherwise.

`Date(2013, 12, 24) ➞ true`

`Date(2013, 0, 23) ➞ false`

`Date(3000, 12, 24) ➞ true`

### Time Complexity:
The time complexity of `TimeForMilkAndCookies` is _O(1)_, or constant time. It performs two comparisons (`month == 12` and `day == 24`), which execute in constant time, regardless of the input values.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires memory for the input parameters (`year`, `month`, `day`) and the return value (a boolean). There is no additional memory usage that scales with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMqa_5g8rtZr1nJPt68mVCg-ldozBvJOXA3QWYyFdUv9AGS5IAkG5f6aiAin7mUO36bqfxW4W8Hr2ii58zMkl7GOIDQendvYBZ__-MlUA45Up7yD4-FQF5ZLhlZo8Y9s6b6j-O2bpxc3a8ycRNFgLEg=w471-h911-s-no-gm?authuser=0)