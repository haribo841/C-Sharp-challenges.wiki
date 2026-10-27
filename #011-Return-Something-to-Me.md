# 011 Return Something to Me

Write a function that returns the string "something" joined with a space " " and the given argument a.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/011%20Return%20Something%20to%20Me.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/011%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program11`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program11
{
    public static string GiveMeSomething(string a) => "something " + a;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Tests11"
~~~

Examples from the current NUnit fixture; see the linked test method for parameter names and assertions:

~~~csharp
[TestCase("a", "something a")]
[TestCase("is cooking", "something is cooking")]
[TestCase(" is cooking", "something  is cooking")]
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [Return Something to Me!](https://edabit.com/challenge/kcPbQts3m7Qb7Xvwe)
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

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOcFLFuntDeA6aVFPsIcouABdjdlHoAT7kX7hYWfjzwQL_L-pOGii28rtSKlm_B1x6t3UXEooCHuQR4X3q1YF6Mbmm7l1SH4RU6ScwuxsTrl2yITxrMqsu2vj-CGwM-fvadYto7F-BPleq88XAzitJL=w1560-h782-s-no-gm?authuser=4)

### Key Observations by Method

1. **Fastest Methods:**

* `Operator+`, `Interpolation`, and `InlineSum` are the fastest across various inputs, with mean execution times ranging from **4.6 ns to 7.7 ns**.
* **Memory Usage:** Low allocations of **48–64 B**.
* **Ratio and Rank:** These methods maintain a low ratio (~1.00), indicating they are highly efficient compared to others.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOfJ3bQ0eWF4vfgmLp46KwGawZRU_fYbNvSYNE0_jnYGsAvDHplJ4QhjtRgi8gctEuSJZp2fLMD_MQWZJwwJGSLdAgHbHip_NOxstiYdnpXkZiSvBnMBKsoC1W3lEBPd73Urtwa35JShPBG_TFsoHf7=w1600-h802-s-no-gm?authuser=4)

2. **Moderately Fast Methods:**

* `StringConcat` and `StringInsertBody` fall into this category, with mean execution times around **6.5–8.4 ns**.
* **Memory Usage:** Low allocations of **48–64 B**, similar to the fastest methods.
* **Ratio:** Slightly higher ratio than the fastest methods, typically ranging from **1.18–1.32**.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOUduKdUVBOPmb7XYixZPXyKbqFE1lj9KFG4gJPqIqYGVCkoKiLa_VsChqwujvsWgs0H7XcOEfGvcltPTbHTrmKeslIxP7Xgv10aD8flt7j7VGu-F_iCE9cwFe47vDcJvNj7ugQan2Ee7aOzBLukJoM=w1600-h802-s-no-gm?authuser=4)
![flowchart](https://lh3.googleusercontent.com/pw/AP1GczNk3aqdXZD_uI7mTPgR-nhjc_nn_TTXhM0omW63k5rrEPlKzc9DOLPES_OV0Sy5-IDQTGvu1J-27545NuSsOPXCEs_fEP-7gpNWO-f0dH14_ZTdW_G1BEWJZWxY5k_BOvf3_bbil6jMo__zE1fp9lqG=w1493-h911-s-no-gm?authuser=4)

3. **Mid-range Performance:**

* `Sum` is somewhat slower than other methods in this range, with an execution time of around **11.8 ns** in the first test and slightly faster in other cases (around 6.6 ns).
* **Memory Usage:** Low allocations of **64 B**.
* **Ratio:** Between **1.71** in the "is cooking" test and **0.96–1.46** for other cases.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPKNVtoOkYORrQpnw7VE3eQAHBok03PZCFe2D4HCSKihLWJE50xXM__tNvfzadvlhatHipdMCYmzNreklNMByxR86SDL0RUW-tXZmURbUseGMAWfMO0xoHYHdEB-3rnrmm1lgqrA5F_8jwgynys5ZAu=w1560-h782-s-no-gm?authuser=4)

4. **Slower Methods:**

* `StringJoin` and `StringJoinBody` are slower, with execution times between **13.8–17.7 ns**.
* **Memory Usage:** Higher allocations, with **88–144 B**.
* **Ratio:** Higher, ranging from **2.05–3.78**, meaning they are about twice as slow as the fastest methods.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczOOWLU7UYg2TR16UzQkPYYhiBAAg8MVQRm-DEQhVutEDHkGQqRc6jAuFJnIOvxwDmKhxHdXpSS5FxACb98-Ml-2pE7c6uHmwsJKKH9jEhAy27JW8e5U8K5mFw83dOuKCzpHJUiU-gPezFm74zMGS6Ps=w1560-h782-s-no-gm?authuser=4)

5. **Slowest Methods:**

* `StringBuilder` and `StringBuilderNew` remain the slowest, with execution times between **15.2–31.2 ns**, depending on the input.
* **Memory Usage:** Highest, at **152–272 B**, due to buffer allocations and internal state management.
* **Ratio:** Between **3.34 and 4.5**, making them significantly slower and more memory-intensive.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczMELGUFd2xjUBTmZPsEKBf5J4jb-mNgEhuL2oMpEIJiWUZrLot9AgEF2o7YgRrMSz88WB9U1OsmRDGFRATZqZh9DqtC8K-LIe_F2cI5H8-IURtQ1Rhoi_tEi95u3cbsfnWrg4tyhHesXfUrXN2u4CCR=w1267-h911-s-no-gm?authuser=4)

</details>
