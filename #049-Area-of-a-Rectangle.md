# [Area of a Rectangle](https://edabit.com/challenge/Brjw6ZuGjmgE5sEsh)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

algebra geometry math

Create a function that calculates the area of a rectangle. If the arguments are invalid, your function must return `-1`.

`area(3, 4) ➞ 12`

`area(10, 11) ➞ 110`

`area(-1, 5) ➞ -1`

`area(0, 2) ➞ -1`

### Time Complexity:
The time complexity of this function is _O(1)_. This function performs a constant amount of work:
It checks two conditions (`h <= 0` and `w <= 0`), which are _O(1)_.
It performs a multiplication (`h * w`) if the conditions are not met, which is also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function only uses a constant amount of space for storing the parameters and result. No additional space is required that grows with input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPib8e-CSMUc3qu6Ohw1FBCLH6km6j-WIkxEaDdJwU2L3RofQZVZ5WwaSRRafc31BimjV1fHr3DLqzifuGhyvPs83T8_SB-WycoFCQKgWpr8hJxCkySvBNV8_hZzdklOrYSmA4X3qQ3Z2CMxi8lyPXi=w448-h911-s-no-gm?authuser=0)