# [Is the Number Less than or Equal to Zero?](https://edabit.com/challenge/7KFAJSSp3pmE8bHhK)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

conditions language_fundamentals validation

Create a function that takes a number as its only argument and returns `true` if it's less than or equal to zero, otherwise return `false`.

`lessThanOrEqualToZero(5) ➞ false`

`lessThanOrEqualToZero(0) ➞ true`

`lessThanOrEqualToZero(-2) ➞ true`

Don't forget to `return` the result.


### Time Complexity:
_O(1)_, which is constant time complexity.

The function performs a single comparison operation (`a <= 0`), which does not depend on the value of `a`. Thus, it will always complete in constant time.

### Space Complexity:
_O(1)_, which is constant space complexity.

The function only requires space to store the input parameter `a` and the return value (a boolean). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMO3VNb4kKISfJCCmoCQs_3aN-aqAjGpNNFKLzJFnZj8cYvp89B79AG0he5smuea70M__N9K2yFNQHIkQ0qLhO1elF7bdUgNhFbFu6orGgd_CIy0MJx_iviOvUMHn5QsPJNgAZeL6y0azIV2ZJoZc92=w1466-h911-s-no-gm?authuser=4)

Important edge cases (behavior you should be aware of):

* `double.NaN <= 0` is **false**, so the function returns `false` for `NaN`.

* `double.NegativeInfinity <= 0` is **true**; `double.PositiveInfinity <= 0` is **false**.

* `-0.0 <= 0` is **true** (IEEE-754 semantics treat `-0.0 == 0.0`).