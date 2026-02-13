# [Frames Per Second](https://edabit.com/challenge/jX2Hjsk5Xf6T3qdur)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

algorithms language_fundamentals math numbers

Create a function that returns the number of frames shown in a given number of minutes for a certain FPS.

`Frames(1, 1) ➞ 60`

`Frames(10, 1) ➞ 600`

`Frames(10, 25) ➞ 15000`

FPS stands for "frames per second" and it's the number of frames a computer screen shows every second.

### Time Complexity:
The time complexity of `frames` is _O(1)_, or constant time. The function performs a fixed number of multiplications, independent of the input values of `minutes` or `fps`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`minutes` and `fps`) and the return value (an integer). No additional memory is allocated that scales with the input size.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPx24f-2jYdYSHAN-L2OHm0zxiNKLUOxTeLWm63r5LdemahL_uiqXRGulh27VKdMLobAdLbLIUbkNVJUhlfJzGK-mG1nnISDGt_utORYkXaZsltkFeUJZsVihDzgDxCX0S5MJgenLd6XxSwOfHrxW3Q=w428-h911-s-no-gm?authuser=0)