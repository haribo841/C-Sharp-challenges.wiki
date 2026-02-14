# [Drinks Allowed?](https://edabit.com/challenge/bzsF34gPLKKD7q7wi)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

conditions language_fundamentals logic validation

A bartender is writing a simple program to determine whether he should serve drinks to someone. He only serves drinks to people **18 and older** and when **he's not on break**.

Given the person's age, and whether break time is in session, create a function which returns whether he should serve drinks.

`ShouldServeDrinks(17, true) ➞ false`

`ShouldServeDrinks(19, false) ➞ true`

`ShouldServeDrinks(30, true) ➞ false`

Return `true` or `false`.

Some countries have a slightly higher drinking age, but for the purposes of this challenge, it will be **18**.

### Time Complexity:
The time complexity of this function is _O(1)_. The function performs a constant number of operations (comparison and logical AND).

### Space Complexity:
The time complexity of this function is _O(1)_. The function only uses a constant amount of space for the parameters `age` and `on_break` and the return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOv3cA4UswoJQ1m2osj69HnR5DrOIZ1gS0qvFStysdhkT-CocyKYq_-DGkfkJeZn8aRbFqZykKcHkzbWwhO4dyBFb0pOw451tsh45RV_vCZ559A1HqhO5yCtMcj4ndP0m1fEtb7gUo0O43aegqbfN5W=w413-h911-s-no-gm?authuser=0)