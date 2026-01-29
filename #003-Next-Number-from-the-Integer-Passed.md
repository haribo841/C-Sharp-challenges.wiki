# [Return the Next Number from the Integer Passed](https://edabit.com/challenge/RzkLShpDgDqG3c45H)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

algebra math numbers

Create a function that takes a number as an argument, increments the number by +1 and returns the result.

`Addition(0) ➞ 1`

`Addition(9) ➞ 10`

`Addition(-3) ➞ -2`

* Don't forget to `return` the result.

### Time Complexity
The time complexity of this function is _O(1)_, which is constant time complexity.
Incrementing a number by 1 is a single arithmetic operation that does not depend on the size of the input. Therefore, it will always complete in constant time.

### Space Complexity
The space complexity of this function is also _O(1)_, which is constant space complexity.
The function only requires space to store the input parameter `num` and the return value (an integer), both of which take a fixed amount of space. It does not use any additional memory that would vary with the size of the input.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOo9lQChbKzskN7wSfGhRqBSJQJ0MzqDARFWYkdXJZrXa_fy2YljBokAJDlXkuaYrCmNcs65uykUpO0EO5FLTbzIZroYhQ4sTJinfiJESbui8OjC3iwE_Rpgu9Bdw7oyRU5TBBYLtjmC4QzQDq8TivO=w1560-h782-s-no-gm?authuser=4)

Don’t rely on `++` on a parameter to mutate the caller, beacuse the parameter is a copy unless it’s `ref`.