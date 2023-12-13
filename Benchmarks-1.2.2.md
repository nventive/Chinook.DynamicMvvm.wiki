```

BenchmarkDotNet v0.13.11, Windows 10 (10.0.19045.3324/22H2/2022Update)
Intel Core i7-10850H CPU 2.70GHz, 1 CPU, 12 logical and 6 physical cores
.NET SDK 7.0.304
  [Host]     : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  DefaultJob : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-SMXNIU : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2


```
| Method                              | Job        | InvocationCount | UnrollFactor | Mean      | Error     | StdDev    | Median    | Gen0   | Gen1   | Allocated |
|------------------------------------ |----------- |---------------- |------------- |----------:|----------:|----------:|----------:|-------:|-------:|----------:|
| CreateViewModel                     | DefaultJob | Default         | 16           |  2.278 μs | 0.0428 μs | 0.0856 μs |  2.284 μs | 0.3204 | 0.3166 |    2023 B |
| ReadProperty_Unresolved             | Job-SMXNIU | 1               | 1            |  2.754 μs | 0.0585 μs | 0.1630 μs |  2.800 μs |      - |      - |    1032 B |
| ReadProperty_Resolved               | Job-SMXNIU | 1               | 1            |  1.409 μs | 0.0322 μs | 0.0902 μs |  1.400 μs |      - |      - |     896 B |
| SetProperty_Unresolved              | Job-SMXNIU | 1               | 1            | 19.147 μs | 0.2796 μs | 0.2615 μs | 19.100 μs |      - |      - |    3016 B |
| SetProperty_Resolved                | Job-SMXNIU | 1               | 1            |  1.957 μs | 0.0428 μs | 0.1074 μs |  2.000 μs |      - |      - |     832 B |
| DisposeViewModel                    | Job-SMXNIU | 1               | 1            |  2.954 μs | 0.0614 μs | 0.0881 μs |  2.950 μs |      - |      - |     776 B |
| SetProperty_Unresolved_WithListener | Job-SMXNIU | 1               | 1            | 21.014 μs | 0.4206 μs | 1.1227 μs | 21.000 μs |      - |      - |    3256 B |
| SetProperty_Resolved_WithListener   | Job-SMXNIU | 1               | 1            |  3.031 μs | 0.0640 μs | 0.1051 μs |  3.000 μs |      - |      - |    1088 B |
| DisposeViewModel_WithListener       | Job-SMXNIU | 1               | 1            |  2.932 μs | 0.0722 μs | 0.2118 μs |  3.000 μs |      - |      - |     776 B |
