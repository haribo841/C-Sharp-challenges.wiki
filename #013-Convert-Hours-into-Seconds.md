# [Convert Hours into Seconds](https://edabit.com/challenge/CtzPuYwxvZwkqxLda)
Published by [superturtle2010](https://edabit.com/user/xW7dMKo9tMju27Gir)

language_fundamentals math numbers

Write a function that converts hours into seconds.

`howManySeconds(2) ➞ 7200`

`howManySeconds(10) ➞ 36000`

`howManySeconds(24) ➞ 86400`

60 seconds in a minute, 60 minutes in an hour

Don't forget to return the result.

### Time Complexity:
The time complexity of the howManySeconds function is  _O(1)_.
Multiplying `hours` by 3600 is a single arithmetic operation that does not depend on the size of the input. Therefore, the function will always complete in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameter `hours` and the return value (an integer). No additional space is required that would vary with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczO1KThsxAh65_zL8WMrGKvQGpA5pfmeM_3RmM1tZ-UmdRbX8-X43zz-Yoo_uHldks6tg2pWELy0YgY8Lk8WjyL9tXbWcsxElHAx1-OnBpThZmvbIsx7jXN_nws7sIprABqwJZyJA3FSi1IvNsBZR5A5=w1560-h782-s-no-gm?authuser=4)

As with many int operations if `hours` is outside the range `[-596523, 596523]` the multiplication will overflow a 32-bit int (in an unchecked context it will wrap).
* Computed bounds: `int.MaxValue / 3600 = 596523` and `ceil(int.MinValue / 3600) = -596523`.
* So only `hours` ∈ `[-596523, 596523]` are guaranteed to produce a correct, non-overflowing `int` result.