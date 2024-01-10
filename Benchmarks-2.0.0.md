```
BenchmarkDotNet v0.13.11, Windows 10 (10.0.19045.3324/22H2/2022Update)
Intel Core i7-10850H CPU 2.70GHz, 1 CPU, 12 logical and 6 physical cores
.NET SDK 7.0.304
  [Host]     : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-LBEITB : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-UTBBDK : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-TUQQBB : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
```

| Method                           | Mean        | Gen0   | Gen1   | Allocated |
|--------------------------------- |------------:|-------:|-------:|----------:|
| CreateViewModel                  |   623.60 ns | 0.0858 | 0.0849 |     544 B |
| CreateViewModel_WithExplicitName |   587.77 ns | 0.0858 | 0.0849 |     544 B |
| DisposeViewModel                 |    62.59 ns |      - |      - |         - |
| GetFromValue_Unresolved          |   427.69 ns | 0.0405 | 0.0401 |     256 B |
| GetFromObservable_Unresolved     |   544.88 ns | 0.0477 | 0.0467 |     304 B |
| GetFromValue_Resolved            |    46.09 ns | 0.0191 |      - |     120 B |
| GetFromObservable_Resolved       |    52.72 ns | 0.0204 |      - |     128 B |
| Set_Unresolved                   | 1,210.68 ns | 0.1106 | 0.0286 |     695 B |
| Set_Resolved                     |    30.67 ns | 0.0038 |      - |      24 B |