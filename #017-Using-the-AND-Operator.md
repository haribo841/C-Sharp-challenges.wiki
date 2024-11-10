# [Using the "&&" Operator](https://edabit.com/challenge/huxpwewKXKxWWdcsr)
Published by [Bjarte](https://edabit.com/user/LLMLqdu88FJrqPENo)

language_fundamentals logic validation

C# has a logical operator `&&`. The `&&` operator takes two boolean values, and returns `true` if both values are `true`.

Consider `a && b`:

* `a` is checked if it is `true` or `false`.
* If `a` is `false`, `false` is returned.
* `b` is checked if it is `true` or `false`.
* If `b` is `false`, `false` is returned.
* Otherwise, `true` is returned (as both `a` and `b` are therefore `true` ).
* Rembember that the default value for bool is `false`. (eg. `var c = new bool();` `c` is `false`.)

The `&&` operator will only return `true` for `true && true`.

Make a function using the `&&` operator.

`And(true, false) ➞ false`

`And(true, true) ➞ true`

`And(false, true) ➞ false`

`And(false, false) ➞ false`

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:SHJqM0lr)

### Time Complexity:
The time complexity of andAnd is _O(1)_, or constant time. Checking the values of `x` and `y` with the `&&` operator is a single operation that does not depend on any input size. Short-circuit evaluation (skipping `y` if `x` is `false`) does not change the time complexity because it remains a single operation.

### Space Complexity:
The space complexity is also _O(1)_.  The function only requires space to store the input parameters `x` and `y` and the return value (a boolean). No additional space is required that varies with input size.

![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:vSMQ12i6)