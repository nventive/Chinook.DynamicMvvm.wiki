```
BenchmarkDotNet v0.13.11, Windows 10 (10.0.19045.3324/22H2/2022Update)
Intel Core i7-10850H CPU 2.70GHz, 1 CPU, 12 logical and 6 physical cores
.NET SDK 7.0.304
  [Host]     : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-DDYUHZ : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-LBSYAR : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-MNZNTF : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
```

| Method                           | Mean        | Gen0   | Gen1   | Allocated |
|--------------------------------- |------------:|-------:|-------:|----------:|
| CreateViewModel                  |   694.22 ns | 0.0858 | 0.0849 |     544 B |
| CreateViewModel_WithExplicitName |   598.86 ns | 0.0858 | 0.0849 |     544 B |
| DisposeViewModel                 |    63.29 ns |      - |      - |         - |
| GetFromValue_Unresolved          |   317.01 ns | 0.0253 | 0.0248 |     160 B |
| GetFromObservable_Unresolved     |   343.79 ns | 0.0315 | 0.0310 |     200 B |
| GetFromValue_Resolved            |    23.23 ns |      - |      - |         - |
| GetFromObservable_Resolved       |    30.41 ns |      - |      - |         - |
| Set_Unresolved                   | 1,391.78 ns | 0.0954 | 0.0248 |     599 B |
| Set_Resolved                     |    30.58 ns | 0.0038 |      - |      24 B |