# [Flip the int Boolean](https://edabit.com/challenge/L2vdn63Hwe7geoZQj)
Published by [Mubashir Hassan](https://edabit.com/user/T6iBEE2jp7f7iEF2P)

bugs data_structures loops numbers

**Mubashir** created an infinite loop! Help him by fixing the code in the code tab to pass this challenge. Look at the examples below to get an idea of what the function should do.

`printArray(1) ➞ [1]`

`printArray(3) ➞ [1, 2, 3]`

`printArray(6) ➞ [1, 2, 3, 4, 5, 6]`

**READ EVERY WORD CAREFULLY, CHARACTER BY CHARACTER!**

Don't overthink this challenge; it's not supposed to be hard.

### Time Complexity:
The time complexity of `flipIntBool` is _O(n)_, where `n = number`. The `for` loop executes `n` iterations and performs a constant-time `Add` on each iteration. `List<T>.Add` is amortized _O(1)_ (resizes cause occasional copies, but the total cost of resizing over all adds is _O(n)_), so the overall time is linear.

### Space Complexity:
The space complexity is also _O(n)_. The method allocates a `List<int>` that contains `n` integers; auxiliary memory (loop counters, temporaries) is constant, so total extra memory grows linearly with `n`.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNzZLi7d0YWrEstzj3-wmlDBAn9jcvktumWNdvf3cdGnwML046_1DKJswQlNjMbrjWuH1uLhGd3COha6EINUF_kPup6qksZ9fO6JcDNQPeheCcnnXCvikm97QPmk8iDoZxygzh7IX_JTiKAjfVLdaKE=w437-h911-s-no-gm?authuser=0)