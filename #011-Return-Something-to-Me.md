# [Return Something to Me!](https://edabit.com/challenge/kcPbQts3m7Qb7Xvwe)
Published by [Caleb Miller‮](https://edabit.com/user/2QziknsznNeMPRh3g)

language_fundamentals strings

Write a function that returns the string "something" joined with a space " " and the given argument a.

`GiveMeSomething("is better than nothing") ➞ "something is better than nothing"`

`GiveMeSomething("Bob Jane") ➞ "something Bob Jane"`

`GiveMeSomething("something") ➞ "something something"`

Assume an input is given.

### Time Complexity:
_O(𝑛 )_, where 𝑛 is the length of the input string `a`.

This is because concatenating strings involves creating a new string that is the combined length of `"something "` and `a`. The time required to create this new string depends linearly on the length of `a`.

### Space Complexity:
_O(𝑛 )_, where 𝑛 is the length of the input string `a`.

The function creates a new string to hold the result, which will have a length equal to `"something "` plus the length of `a`. The space required for this new string grows linearly with the length of a.

![flowchart]()**WIP**