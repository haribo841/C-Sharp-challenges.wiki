# [Is the Word Singular or Plural?](https://edabit.com/challenge/virMEraL59KKGQdDv)
Published by [Pickle](https://edabit.com/user/zzaD2EtTFR7PK52kY)

conditions strings validation

Create a function that takes in a word and determines whether or not it is plural. A plural word is one that ends in "s".

`IsPlural("changes") ➞ true`

`IsPlural("change") ➞ false`

`IsPlural("dudes") ➞ true`

`IsPlural("magic") ➞ false`

Don't forget to `return` the result.

Remember that return `true` _(boolean)_ is not the same as return `"true"` _(string)_.

This is an oversimplification of the English language. We are ignoring edge cases like "goose" and "geese", "fungus" and "fungi", etc.

### Time Complexity:
The time complexity is _O(1)_. Accessing the last character of a string (`word[^1]` or `word[word.Length - 1]`) is a constant time operation.

### Space Complexity:
The space complexity is _O(1)_. The function uses no extra space apart from the input and a few fixed-size variables.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:kr2kg0lu)