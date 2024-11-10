# [Football Points](https://edabit.com/challenge/R8hKBE5wcNivmtPQ7)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algebra math numbers

Create a function that takes the number of `wins`, `draws` and `losses` and calculates the number of points a football team has obtained so far.
* `wins` get 3 points
* `draws` get 1 point
* `losses` get 0 points

`FootballPoints(3, 4, 2) ➞ 13`

`FootballPoints(5, 0, 2) ➞ 15`

`FootballPoints(0, 0, 1) ➞ 0`

Inputs will be numbers greater than or equal to `0`.

### Time Complexity:
The time complexity of `footballPoints` is _O(1)_, or constant time. The function performs a fixed number of operations (three multiplications and two additions), all of which are independent of the size of the input values. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters (`wins`, `draws`, and `losses`) and the return value (an integer). No additional space is required that varies with input size.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:E8VZ10P3)