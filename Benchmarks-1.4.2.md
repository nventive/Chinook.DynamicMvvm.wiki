```

BenchmarkDotNet v0.13.11, Windows 10 (10.0.19045.3324/22H2/2022Update)
Intel Core i7-10850H CPU 2.70GHz, 1 CPU, 12 logical and 6 physical cores
.NET SDK 7.0.304
  [Host]     : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  DefaultJob : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2
  Job-PVCBIR : .NET 7.0.7 (7.0.723.27404), X64 RyuJIT AVX2


```
| Method                              | Job        | InvocationCount | UnrollFactor | Mean      | Error     | StdDev    | Median    | Gen0   | Gen1   | Gen2   | Allocated |
|------------------------------------ |----------- |---------------- |------------- |----------:|----------:|----------:|----------:|-------:|-------:|-------:|----------:|
| CreateViewModel                     | DefaultJob | Default         | 16           |  1.280 μs | 0.0255 μs | 0.0615 μs |  1.268 μs | 0.1488 | 0.1450 | 0.0019 |     936 B |
| CreateViewModel_WithExplicitName    | DefaultJob | Default         | 16           |  1.193 μs | 0.0236 μs | 0.0419 μs |  1.188 μs | 0.1488 | 0.1469 |      - |     936 B |
| ReadProperty_Unresolved             | Job-PVCBIR | 1               | 1            |  2.810 μs | 0.0599 μs | 0.1376 μs |  2.800 μs |      - |      - |      - |     856 B |
| ReadProperty_Resolved               | Job-PVCBIR | 1               | 1            |  1.515 μs | 0.0342 μs | 0.0941 μs |  1.500 μs |      - |      - |      - |     720 B |
| SetProperty_Unresolved              | Job-PVCBIR | 1               | 1            | 19.909 μs | 0.4667 μs | 1.3389 μs | 19.800 μs |      - |      - |      - |    2592 B |
| SetProperty_Resolved                | Job-PVCBIR | 1               | 1            |  1.831 μs | 0.0401 μs | 0.0763 μs |  1.800 μs |      - |      - |      - |     656 B |
| DisposeViewModel                    | Job-PVCBIR | 1               | 1            |  1.335 μs | 0.0318 μs | 0.0880 μs |  1.300 μs |      - |      - |      - |     600 B |
| SetProperty_Unresolved_WithListener | Job-PVCBIR | 1               | 1            | 21.604 μs | 0.4888 μs | 1.3627 μs | 21.600 μs |      - |      - |      - |    2616 B |
| SetProperty_Resolved_WithListener   | Job-PVCBIR | 1               | 1            |  2.625 μs | 0.0730 μs | 0.2047 μs |  2.600 μs |      - |      - |      - |     680 B |
| DisposeViewModel_WithListener       | Job-PVCBIR | 1               | 1            |  1.417 μs | 0.0344 μs | 0.0943 μs |  1.400 μs |      - |      - |      - |     600 B |
