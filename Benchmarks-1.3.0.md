```

BenchmarkDotNet v0.13.11, Windows 10 (10.0.19045.3324/22H2/2022Update)
Intel Core i7-10850H CPU 2.70GHz, 1 CPU, 12 logical and 6 physical cores
.NET SDK 7.0.304
  [Host]     : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  DefaultJob : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-IJONIQ : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2


```
| Method                              | Job        | InvocationCount | UnrollFactor | Mean      | Error     | StdDev    | Median    | Gen0   | Gen1   | Allocated |
|------------------------------------ |----------- |---------------- |------------- |----------:|----------:|----------:|----------:|-------:|-------:|----------:|
| CreateViewModel                     | DefaultJob | Default         | 16           |  2.057 μs | 0.0411 μs | 0.1038 μs |  2.043 μs | 0.2785 | 0.2747 |    1760 B |
| CreateViewModel_WithExplicitName    | DefaultJob | Default         | 16           |  2.077 μs | 0.0412 μs | 0.0793 μs |  2.075 μs | 0.2785 | 0.2747 |    1760 B |
| ReadProperty_Unresolved             | Job-IJONIQ | 1               | 1            |  2.866 μs | 0.0669 μs | 0.1897 μs |  2.900 μs |      - |      - |     856 B |
| ReadProperty_Resolved               | Job-IJONIQ | 1               | 1            |  1.423 μs | 0.0324 μs | 0.0836 μs |  1.400 μs |      - |      - |     720 B |
| SetProperty_Unresolved              | Job-IJONIQ | 1               | 1            | 22.519 μs | 0.4499 μs | 0.7004 μs | 22.500 μs |      - |      - |    2592 B |
| SetProperty_Resolved                | Job-IJONIQ | 1               | 1            |  1.837 μs | 0.0407 μs | 0.0927 μs |  1.800 μs |      - |      - |     656 B |
| DisposeViewModel                    | Job-IJONIQ | 1               | 1            |  1.340 μs | 0.0305 μs | 0.0771 μs |  1.300 μs |      - |      - |     600 B |
| SetProperty_Unresolved_WithListener | Job-IJONIQ | 1               | 1            | 21.484 μs | 0.6075 μs | 1.6423 μs | 21.100 μs |      - |      - |    2616 B |
| SetProperty_Resolved_WithListener   | Job-IJONIQ | 1               | 1            |  2.303 μs | 0.0524 μs | 0.1434 μs |  2.300 μs |      - |      - |     680 B |
| DisposeViewModel_WithListener       | Job-IJONIQ | 1               | 1            |  1.301 μs | 0.0297 μs | 0.0828 μs |  1.300 μs |      - |      - |     600 B |
