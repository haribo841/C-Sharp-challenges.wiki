# 000 True

Return the boolean value `true`. The source compares method, property, static-field and constant access with BenchmarkDotNet; the method uses the existing read-only property while preserving its callable interface.

[Current solution](https://github.com/haribo841/C-Sharp-challenges/blob/main/Challenges/Edabit/0%20Very%20Easy/000%20True.cs) | [NUnit tests](https://github.com/haribo841/C-Sharp-challenges/blob/main/Tests/Edabit/0%20Very%20Easy/000%20Test.cs) | [Catalog](Home)

## Current implementation

The excerpt below is from `Program`. The linked source file retains any required imports and benchmark classes.

~~~csharp
public static class Program
{
    [MethodImpl(MethodImplOptions.AggressiveInlining)]
    public static bool ReturnTrue() => AlwaysTrue;
    public static bool AlwaysTrue => true;
    public static readonly bool trueField = true;
    public const bool TrueConst = true;
}
~~~

## Tests

Run this exercise's fixture from the repository root:

~~~powershell
dotnet test Tests/Tests.csproj --configuration Release --filter "FullyQualifiedName~Tests.Test0"
~~~

The complete test file is linked above; the examples shown here are not a replacement for running the tests.

## Original notes and diagrams

<details>
<summary>Preserved historical explanation and reference material</summary>

These notes may describe older implementations, numbering, diagrams or timings. They were not re-benchmarked for this update. The current implementation and tests linked above are authoritative.

## [How Edabit Works](https://edabit.com/challenge/ErLPB5BcrE7yhHhKN)
Published by [Николай](https://edabit.com/user/5ANQoBhhGDbnZ4rAQ)

language_fundamentals strings validation

This is an introduction to how challenges on Edabit work. Starter function looks like this:
```
public class Program
{
    public static bool ReturnTrue()
    {

    }
}
```
All you have to do is type `return true;` between the curly braces `{ }`.

### Time Complexity
The time complexity of this function is _O(1)_, which is constant time complexity.
This is because it performs a single operation: returning the boolean value `true`. No matter how many times the function is called or what inputs might be (if it had any), the function will always complete in constant time.

### Space Complexity
The space complexity of this function is also _O(1)_, which is constant space complexity.
It doesn’t use any additional memory that scales with input size or any variables that would consume additional space. It only stores a constant boolean value (`true`) in memory temporarily for the return.

![flowchart](https://lh3.googleusercontent.com/pw/AP1GczPfzKp4_C6omd1c-TsIGICj4-86l9hJsgUgB2F0H3BN3sb9yDIVsvXlqSLgiQKHqQZ0PXxUhY-gBiyMVKadoH5FuUIxVg0GCy-VcdeT7zuhTxb0WaW1SFVGa3uSGTT9fKd8MJ_cxVPmt1BbhulTRiux=w1560-h443-s-no-gm?authuser=4)

| Method         | Mean      | Error     | StdDev    | Median    | Rank | Allocated | machine-code level|
|--------------- |----------:|----------:|----------:|----------:|-----:|----------:|----------:|
| MethodCall     | 0.0010 ns | 0.0016 ns | 0.0015 ns | 0.0000 ns |    1 |         - |→ inlined → folded to constant|
| PropertyAccess | 0.0021 ns | 0.0035 ns | 0.0031 ns | 0.0000 ns |    1 |         - |→ inlined → folded to constant|
| FieldAccess    | 0.0015 ns | 0.0046 ns | 0.0041 ns | 0.0000 ns |    1 |         - |→ loaded or folded|
| ConstantAccess | 0.0210 ns | 0.0167 ns | 0.0223 ns | 0.0166 ns |    1 |         - |const → compile-time literal|
| | | | | | | |benchmark method body → effectively empty

Values like `0.001 ns` or `0.02 ns` are physically impossible on real hardware. A single CPU cycle is ~0.3 ns at 3 GHz. Anything below that is an artifact of BenchmarkDotNet’s statistical model once the JIT removes all meaningful work.

Median equal zero means that in most measurements there was no executable code left to time. The JIT constant-folded and/or eliminated the entire benchmark body.

Those differences are **not execution cost**. They are noise, and they do **not** mean that `ConstantAccess` is slower.

In disassembly terms, most benchmarks reduce to something like:
```
ret
```
or
```
mov eax, 1
ret
```
and sometimes even that is eliminated. All variants compile to equivalent machine code.

</details>
