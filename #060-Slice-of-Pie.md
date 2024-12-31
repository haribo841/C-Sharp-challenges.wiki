# [Slice of Pie](https://edabit.com/challenge/9tTqTYFzSEPC6me4u)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

algebra math validation

Create a function that determines whether or not it's possible to split a pie fairly given these three parameters:

1. Total number of slices.
2. Number of recipients.
3. How many slices each person gets.

The function will be in this form:

`EqualSlices(total slices, no. recipients, slices each)`

```
EqualSlices(11, 5, 2) ➞ true
// 5 people x 2 slices each = 10 slices < 11 slices
```

```
EqualSlices(11, 5, 3) ➞ false
// 5 people x 3 slices each = 15 slices > 11 slices
```

`EqualSlices(8, 3, 2) ➞ true`

`EqualSlices(8, 3, 3) ➞ false`

`EqualSlices(24, 12, 2) ➞ true`

Return (trivially) `true` if there are zero people.

It's fine not to use the entire pie.

All test parameters are integers.

Don't forget to `return` the result.

### Time Complexity:
The time complexity is _O(1)_. The function performs only a **single arithmetic multiplication and comparison**, regardless of input size.

### Space Complexity:
The space complexity is _O(1)_. The function does not allocate additional space; it only uses a few integer variables to store intermediate results.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:fYCZlv1A)