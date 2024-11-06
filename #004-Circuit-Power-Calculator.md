# [Circuit Power Calculator](https://edabit.com/challenge/L2fwjYi9YixY8kJfK)
Published by [MattDESTROYER](https://edabit.com/user/qvCppNAZjAkNdBSu6)

math numbers

Create a function that takes `voltage` and `current` and returns the calculated **power**.

`CircuitPower(230, 10) ➞ 2300`

`CircuitPower(110, 3) ➞ 330`

`CircuitPower(480, 20) ➞ 9600`

`power` is `voltage` multiplied by `current`

### Time Complexity:
The time complexity of this function is _O(1)_, which is constant time complexity.
Multiplying `voltage` by `current` is a single arithmetic operation, and its execution time does not depend on the values of `voltage` or `current`. Thus, the function will always complete in constant time.

### Space Complexity:
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires space to store the input parameters `voltage` and `current`, as well as the return value (an integer). No additional space is required that would vary with the size of the input.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:smdc1XaE)