# [Sum of Polygon Angles](https://edabit.com/challenge/jkK6QYQeokdRFPCi7)
Published by [Werdna](https://edabit.com/user/buX4mCQhtXCfBjeno)

functional_programming math numbers

Given an n-sided regular polygon `n`, return the total **sum of internal angles** (in degrees).

`SumPolygon(3) ➞ 180`

`SumPolygon(4) ➞ 360`

`SumPolygon(6) ➞ 720`

`n` will always be greater than 2.

The formula **(n - 2) x 180** gives the sum of all the measures of the angles of an **n-sided** polygon.

### Time Complexity:
The time complexity of the `sumPolygon` function is  _O(1)_.
Calculating the internal angle sum involves a single arithmetic operation: subtracting 2 from `num` and then multiplying by 180. This does not depend on the size of `num`, so the function will always execute in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameter num and the return value (an integer). No additional space is required that varies with input size.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:l7rf7zEq)