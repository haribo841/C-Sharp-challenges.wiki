# [Divides Evenly](https://edabit.com/challenge/ghJ7G5jtKprtjfep2)
Published by [Sover David](https://edabit.com/user/az4cHcNAEbzZwEdpR)

math numbers validation

Given two integers, `a` and `b`, return `true` if `a` can be divided evenly by `b`. Return `false` otherwise.

```
dividesEvenly(98, 7) ➞ true
// 98/7 = 14 
```

```
dividesEvenly(85, 4) ➞ false
// 85/4 = 21.25
```

`a` will always be greater than or equal to `b`.

### Time Complexity:
The time complexity of `dividesEvenly` is _O(1)_. The function performs a single modulus operation (`a % b`), which completes in constant time, regardless of the values of `a` and `b`.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`a` and `b`) and the return value (a boolean). No additional space is used that varies with the input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:aEq8f24z)