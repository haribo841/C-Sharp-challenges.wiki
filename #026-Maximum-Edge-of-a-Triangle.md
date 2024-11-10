# [Maximum Edge of a Triangle](https://edabit.com/challenge/ghJ7G5jtKprtjfep2)
Published by [Sover David](https://edabit.com/user/az4cHcNAEbzZwEdpR)

algorithms math numbers

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

`nextEdge(8, 10) ➞ 17`

`nextEdge(5, 7) ➞ 11`

`nextEdge(9, 2) ➞ 10`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

`(side1 + side2) - 1` = maximum range of third edge.

The side lengths of the triangle are positive integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `nextEdge` is _O(1)_, or constant time. The function performs a single modulus operation (`a % b`), which completes in constant time, regardless of the values of `a` and `b`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`a` and `b`) and the return value (a boolean). No additional space is used that varies with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:aEq8f24z)