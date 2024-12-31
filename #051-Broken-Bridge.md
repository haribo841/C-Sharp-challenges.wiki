# [Broken Bridge](https://edabit.com/challenge/CtRJzrY2aPgoqSFAr)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals strings validation

Create a function which validates whether a bridge is safe to walk on (i.e. has no gaps in it to fall through).

`IsSafeBridge("####") ➞ true`

`IsSafeBridge("## ####") ➞ false`

`IsSafeBridge("#") ➞ true`

You can expect the bridge's ends connecting it to its surrounding.

### Time Complexity:
The time complexity of this function is _O(n)_. The function uses the `Contains` method, which in the worst case, scans each character in `str` to find a space.

### Space Complexity:
The time complexity of this function is _O(1)_. The function uses a constant amount of space for temporary variables and the return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:aNjd94Ao)