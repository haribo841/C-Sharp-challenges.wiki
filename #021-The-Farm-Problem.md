# [The Farm Problem](https://edabit.com/challenge/4AaTbg5NuA8eSijcr)
Published by [Helen Yu](https://edabit.com/user/mNMQvcxKSSvqqMYCH)

algorithms language_fundamentals math 

In this challenge, a farmer is asking you to tell him how many legs can be counted among all his animals. The farmer breeds three species:

* `chickens` = 2 legs
* `cows` = 4 legs
* `pigs` = 4 legs

The farmer has counted his animals and he gives you a subtotal for each species. You have to implement a function that returns the **total number of legs** of all the animals.

`animals(2, 3, 5) ➞ 36`

`animals(1, 2, 3) ➞ 22`

`animals(5, 2, 8) ➞ 50`

Don't forget to `return` the result.

The order of animals passed is `animals(chickens, cows, pigs)`.

Remember that the farmer wants to know the total number of legs and not the total number of animals.

### Time Complexity:
The time complexity of `animals` is _O(1)_, or constant time. The function performs a fixed number of operations: three multiplications and two additions, all of which are independent of the size of the input values. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters (`chickens`, `cows`, and `pigs`) and the return value (an integer). No additional space is required that varies with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPIjTIvZ3yqF06QTuJ_OOqbKlrF3BqG68KcKQ-qGYxQkm-Wo3WHHCoQX1IonYD4iAMzjXmr2F1VS_kK6NdZBMRnhLGlZW-4URX25MU7H7vn1fhE3spV5TIQKqpgpU4CQ65b4vPo7_GuWg7H9Dc7SPXr=w1600-h802-s-no-gm?authuser=4)


Implementation | Relative speed | Notes
-- | -- | --
Animals_Mul | Fastest (tie) | Simple arithmetic, JIT optimizes fully
Animals_Grouped | Fastest (tie) | Same generated machine code as Mul
Animals_Expanded | Fastest (tie) | Often optimized to zero-cost by JIT
Animals_Shift | Fastest (tie) | No advantage over multiplication
Animals_Checked | Slowest | Extra overflow checks prevent full optimization