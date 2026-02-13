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

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPKpzEvQwro271LrKAinaSsBTU7lVcWmsXfH3VzYrJgnccovTZI6s5c6yljuCfTyaW1EEVGatkXG6wmmexNIXSis5oC0cEUI_BQg0ckoIe_IDyRJWA-ZJjru3eE5VMlzsudAe8gx-BDPv-VzTHjHlyd=w713-h911-s-no-gm?authuser=0)