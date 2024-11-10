# [Convert Hours and Minutes into Seconds](https://edabit.com/challenge/w4zoyCnvRGspesAxZ)
Published by [Robert Halliday](https://edabit.com/user/jAF3wf755tumsRz3P)

language_fundamentals math

Write a function that takes two integers (`hours`, `minutes`), converts them to seconds, and adds them.

`Convert(1, 3) ➞ 3780`

`Convert(2, 0) ➞ 7200`

`Convert(0, 0) ➞ 0`

Don't forget to `return` the result.

### Time Complexity:
The time complexity of `convert` is _O(1)_, or constant time. The function performs a fixed number of operations (two multiplications and one addition), which are independent of the values of `hours` and `minutes`. Therefore, it always completes in constant time.

### Space Complexity:
The space complexity is also _O(1)_. The function only requires space for the input parameters (`hours` and `minutes`) and the return value (an integer). No additional space is required that scales with input size.
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:ztT88TF7)