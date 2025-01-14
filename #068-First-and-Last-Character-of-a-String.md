# [Concatenating First and Last Character of a String](https://edabit.com/challenge/ZepSgKMRwr8cGxMxf)
Published by [Nomore](https://edabit.com/user/p6ESyNjSyY6QbwMDW)

language_fundamentals strings

Create a function that takes a string and returns the concatenated first and last character.

`FirstLast("forza") ➞ "fa"`

`FirstLast("kali") ➞ "ki"`

`FirstLast("always") ➞ "as"`

`FirstLast("love") ➞ "le"`

`FirstLast("edabit") ➞ "et"`

There is no empty string.

---

This table compares eleven approaches for combining the first and last characters of a string, including their time complexity, space complexity, memory usage, and speed ranking.

| **Approach**           | **Time Complexity** | **Space Complexity** | **Memory Usage (Allocated)** | **Rank (Speed)** |
|-------------------------|---------------------|-----------------------|------------------------------|------------------|
| **Span<char>**          | `O(1)`             | `O(1)`               | 32 B                         | **1**           |
| **New Array**           | `O(1)`             | `O(1)`               | 64 B                         | 2                |
| **String.Insert**       | `O(1²)`             | `O(n)`               | 136 B                        | 3                |
| **String.Join**         | `O(1)`             | `O(n)`               | 136 B                        | 3                |
| **StringBuilder**       | `O(1)`             | `O(n)`               | 136 B                        | 3                |
| **String.Concat**       | `O(1)`             | `O(n)`               | 104 B                        | 4                |
| **String Interpolation**| `O(1)`             | `O(1)`               | 32 B                         | 5                |
| **+ Operator**                | `O(1)`             | `O(n)`               | 80 B                         | 6                |
| **String.Format**       | `O(1)`             | `O(n)`               | 80 B                         | **7**           |

---

Span:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:US1Qi6M8)
Array:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:pLHTytps)
Insert:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:WGDtfshe)
Join:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:yZZFrWHo)
StringBuilder:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:uF46uHKO)
Concat:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:UiNZcwhR)
Interpolation:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:O7tvH5wK)
Concatenation:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:e8rLMdGI)
Format:
![flowchart](https://diagrams.helpful.dev/d-r2/d-r2:sTLKkPK1)