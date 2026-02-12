# [Maximum Edge of a Triangle](https://edabit.com/challenge/BFv477kwQm7HDHb6p)
Published by [Robert Halliday](https://edabit.com/user/jAF3wf755tumsRz3P)

algorithms math numbers

Create a function that finds the maximum range of a triangle's third edge, where the side lengths are all integers.

`NextEdge(8, 10) ➞ 17`

`NextEdge(5, 7) ➞ 11`

`NextEdge(9, 2) ➞ 10`

`(side1 + side2) - 1` = maximum range of third edge.

The side lengths of the triangle are positive integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `nextEdge` is _O(1)_, or constant time. The function performs a fixed number of operations (one addition and one subtraction(or decremenation)), regardless of the values of `side1` and `side2`. Thus, the function completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space to store the input parameters (`side1` and `side2`) and the return value (an integer). There is no additional memory allocation that varies with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNY30hxA65r3ia2J40KltoWSGaSsprwwPx_GnVfPN52f7SnMGGlDHrGgOcDqEA6as8ysG9KnuXrYyFmYmWSDF0knB3UJvrdLs1cq8SaCX-maClM8DOnTYTihH3cVBGcnp-pdrcHZSlYLBYWOHBEJEsy=w417-h911-s-no-gm?authuser=0)