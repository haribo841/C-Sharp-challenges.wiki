# [Compare Strings by Count of Characters](https://edabit.com/challenge/QEKnEcp9cC6svyaBi)
Published by [supafly](https://edabit.com/user/A9TzwKhGsRfk2D2sk)

conditions strings validation

Create a function that takes two strings as arguments and return either `true` or `false` depending on whether the total number of characters in the first string is equal to the total number of characters in the second string.

`Comp("AB", "CD") ➞ true`

`Comp("ABC", "DE") ➞ false`

`Comp("hello", "edabit") ➞ false`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of this function is _O(1)_. Accessing the Length property of a string in C# is an _O(1)_ operation because the length is precomputed and stored.

### Space Complexity:
The time complexity of this function is _O(1)_. The function does not allocate any additional space that scales with input size; it only needs a constant amount of space for the parameters and return value.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczN214kxk5IvSt2s2VFjuPEeNIM4I4X0trSVIf4HCFsaUX06E3t4_aF_DFuix24mhYc5XcY0E2zTdsXUTQra65nNZ704sVjklEy4cx1ig8-m8qNYxMyqI4nFgkktZM5zccT_gExoqaY0PknxblZVnC_S=w407-h911-s-no-gm?authuser=0)