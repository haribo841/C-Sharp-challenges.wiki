# [Find the Perimeter of a Rectangle](https://edabit.com/challenge/Xu35uEo7JdGP35AKF)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

formatting language_fundamentals strings

Create a function that takes a name and returns a greeting in the form of a string.

`HelloName("Gerald") ➞ "Hello Gerald!"`

`HelloName("Tiffany") ➞ "Hello Tiffany!"`

`HelloName("Ed") ➞ "Hello Ed!"`

The input is always a name (as string).

Don't forget the exclamation mark!

### Time Complexity:
The time complexity of `helloName` is _O(n)_, , where 𝑛 is the length of the input string `name`. This is because concatenating strings involves creating a new string with a length that includes `"Hello "`, `name`, and `"!"`. The time required to create this new string depends linearly on the length of `name`.

### Space Complexity:
The space complexity is also _O(n)_, where 𝑛 is the length of the input string `name`. The function creates a new string to hold the result, which has a length proportional to `name`. Therefore, the space required grows linearly with the length of the input string.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPgznpAsuEBJNNE6ow1NBE7x3pFaNUWxBTUIBxMWqgi0nqpJ_r6BeVpczmaDtlcZ2jEqElIRODIDk8fgBV9W5thuHKUt9HQbPil09dwSufOtYsNFJzdsYuYtx5EaEcPxQaHhujm3ICPdlBDsP7qdC5l=w1560-h782-s-no-gm?authuser=4)