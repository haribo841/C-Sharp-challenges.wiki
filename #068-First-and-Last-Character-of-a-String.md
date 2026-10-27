# 068 First and Last Character of a String

Create a function that takes a string and returns the concatenated first and last character.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/068%20First%20and%20Last%20Character%20of%20a%20String.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/068%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program68`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program68
{
    public static string FirstLast(string str)
    {
        Span<char> buffer = stackalloc char[2]; // Allocate on the stack
        buffer[0] = str[0];
        buffer[1] = str[^1];
        return new string(buffer);
    }
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests68"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("forza", "fa")]
[TestCase("kali", "ki")]
[TestCase("always", "as")]
[TestCase("love", "le")]
[TestCase("supernatural", "sl")]
[TestCase("edabit", "et")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Concatenating First and Last Character of a String](https://edabit.com/challenge/ZepSgKMRwr8cGxMxf)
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

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNyp7ZsfXkktT2QkZisl182zgtBw6c0P3exEb2Hu_tyxLIYCFMIiEYOaxW-P6z4v7XSqEZEZI8ZCVFxJDYDkGK01JokciwVCl_epHM2kTaknyMLwbRWUmIbtWgufH_6kvZQGic9tBEtwnHyaGwwib4J=w1101-h911-s-no-gm?authuser=4)

Array:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOb1xBdsP-_8Cyvj_YmxgXEGp04UtUdIZLZrDTJDDuGzzS1jVG4J6Cx-zeKrdJtVX148UXh9wObrwrGbgcV0Zg3gI_dYU0mFSpYPeiyyTn87inxX_ftE7tAFz_bYHqdQZrhxEImGBxli6l1A4vANJAY=w1114-h911-s-no-gm?authuser=4)

Insert:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMXHwf6MT894Cd89cWn9Sh8xJjF_b3ha0r8cye4DxdUXNkjEBjTPcPlVXx4IZKnqYt21A0ANTgcCqMGQfiNKbsR5DMfkGS7F_Hrbh-T9WpKa2_cbla08uY4ARIowznb1FVQAqxr2g293g4QPcDde-mA=w1267-h911-s-no-gm?authuser=4)

Join:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOFv7f-D0-iyB4gupkFPgRx_S8vx7ahYz07ODem3Jp2A2H2E8L-fDielUQSU14OC4MjEsF5AkXoq6OoAY23C5nkazCDTC1PlKKsN4XyAeVTSLQ1cqfK4ykZW2HTey-lpeq_3Wbv1x3L57snGlr13o6G=w1560-h782-s-no-gm?authuser=4)

StringBuilder:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOX_-4E1P2YD5Uz_BxDPduridrpxz6X7qlYM57GTVUnMiy3FBSJJoSC-xDIRApe7kBA5iyTyzerLxbx11dTMVP6TwiFdbLMZHFIIuNuhtzTOvhcOfPh-0g0hRTiftO4gZUz6fYg_u_Ne_LWoI7hGV4f=w1101-h911-s-no-gm?authuser=4)

Concat:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNdy8Tl9gi6ZwEsrjUv1XERu5t385iUYeI8eJBb0mIcsTeT6MAkxq1d0kdB4POjYshkoZos9vuBgbeBwftY-NZge5-Wb1iM7ECUzjkXCe5DCWlkEBPJdy0D7aK_Sv_z8w4HlC1FtwFrIz4U9Py9-kwh=w1560-h782-s-no-gm?authuser=4)

Interpolation:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOXNd49XDYu6ShMl6NbgX5FzJvZsT9TuUn2egYpHuwNp3qV5aL1fSnlsL2WGP55vTfoYEQ-6ifDolrgOgt3h5V2HW8sLFTwOJPIBMoIrYuIQ8aHDMHmy3zfBNVVM39i_cg6ySy2cgR2CqqrToHSABsy=w1429-h911-s-no-gm?authuser=4)

Concatenation:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczO-Z83vCi-_j7fzuCb8GsZG4qfQC71ZH-4Mmc0Kboq29oo_R8j6kDezOjkmHQbGF2jlv6VE0WqQPJdvm_wuntxFXAmv_NXO5zV8vsp3gLOUkVPGIUCOemTdaWc-aXf9ggydW_4jayxqxgg18RWCT16U=w1560-h782-s-no-gm?authuser=4)

Format:

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOn1ORPfoOVES_uj6rgd2jc4U7khxloFRA82CK1riUJONeJZ1-p-fyTjkk5yY7Sh9V2LbJYzxG9c9y8GT8DDs1Iod39Ro5lFiro7Zwsna8I2_kfokHIDb7qQoQ2V59af0hxxb0XLwCgEOQldiu5Hgae=w1560-h782-s-no-gm?authuser=4)

</details>
