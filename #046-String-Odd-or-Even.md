# [Is the String Odd or Even?](https://edabit.com/challenge/MtBza9fC7LJ3SzQee)
Published by [superturtle2010](https://edabit.com/user/xW7dMKo9tMju27Gir)

conditions strings validation

Given a string, return `true` if its length is even or `false` if the length is odd.

```
oddOrEven("apples") ➞ true
// The word "apples" has 6 characters.
// 6 is an even number, so the program outputs true.
```

```
oddOrEven("pears") ➞ false
// "pears" has 5 letters, and 5 is odd.
// Therefore the program outputs false.
```

`oddOrEven("cherry") ➞ true`

### Time Complexity:
The time complexity of this function is _O(1)_. Accessing the Length property of a string in C# is an _O(1)_ operation because the length is precomputed and stored. The modulus operation and comparison are also _O(1)_.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional space that scales with input size; it only needs a constant amount of space for the parameters and return value.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:wasYZSxd)