# [Profitable Gamble](https://edabit.com/challenge/ipGXGwbJ3e8aBEu3r)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

conditions math validation

Create a function that takes three arguments `prob`, `prize`, `pay` and returns `true` if `prob * prize > pay`; otherwise return `false`.

To illustrate:

`ProfitableGamble(0.2, 50, 9)`

... should yield `true`, since the net profit is 1 (0.2 * 50 - 9), and 1 > 0.

`ProfitableGamble(0.2, 50, 9) ➞ true`

`ProfitableGamble(0.9, 1, 2) ➞ false`

`ProfitableGamble(0.9, 3, 2) ➞ true`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

A profitable gamble is a game that yields a positive net profit, where net profit is calculated in the following manner: net_outcome = probability_of_winning * prize - cost_of_playing.

### Time Complexity:
The time complexity of `profitableGamble` is _O(1)_. The function performs a fixed number of operations (one multiplication and one comparison) regardless of the input values.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`prob`, `prize`, and `pay`) and the return value (a boolean). No additional memory is allocated that scales with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:pCPJjIda)