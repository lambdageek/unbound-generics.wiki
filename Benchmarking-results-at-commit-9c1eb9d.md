Here's what I get from `cabal bench` on my ([@lambdageek](https://github.com/lambdageek/)) laptop on commit [ 9c1eb9d](https://github.com/lambdageek/unbound-generics/commit/9c1eb9d14ddf7b1f997a939f68213c16879b7370)

```
Running 1 benchmarks...
Benchmark benchmark-unbound-generics: RUNNING...
benchmarking unbound-generics/freshen eta term of size 10
time                 26.24 μs   (25.98 μs .. 26.56 μs)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 26.08 μs   (25.93 μs .. 26.35 μs)
std dev              665.9 ns   (467.4 ns .. 905.9 ns)
variance introduced by outliers: 26% (moderately inflated)

benchmarking unbound-generics/freshen eta term of size 20
time                 90.54 μs   (89.90 μs .. 91.32 μs)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 90.15 μs   (89.83 μs .. 90.87 μs)
std dev              1.565 μs   (1.001 μs .. 2.460 μs)
variance introduced by outliers: 12% (moderately inflated)

benchmarking unbound-generics/freshen eta term of size 30
time                 198.6 μs   (196.0 μs .. 202.0 μs)
                     0.998 R²   (0.995 R² .. 1.000 R²)
mean                 197.7 μs   (196.4 μs .. 200.5 μs)
std dev              6.148 μs   (2.732 μs .. 11.59 μs)
variance introduced by outliers: 27% (moderately inflated)

benchmarking unbound-generics/freshen eta term of size 40
time                 389.2 μs   (386.4 μs .. 392.9 μs)
                     0.998 R²   (0.995 R² .. 1.000 R²)
mean                 389.5 μs   (386.7 μs .. 397.6 μs)
std dev              15.80 μs   (4.352 μs .. 32.66 μs)
variance introduced by outliers: 36% (moderately inflated)

benchmarking unbound-generics/freshen eta term of size 50
time                 852.1 μs   (798.3 μs .. 888.1 μs)
                     0.983 R²   (0.978 R² .. 0.989 R²)
mean                 765.1 μs   (745.1 μs .. 790.2 μs)
std dev              74.24 μs   (60.23 μs .. 87.19 μs)
variance introduced by outliers: 73% (severely inflated)

benchmarking unbound-generics/freshen eta term of size 100
time                 4.593 ms   (4.575 ms .. 4.608 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 4.580 ms   (4.574 ms .. 4.589 ms)
std dev              20.82 μs   (13.25 μs .. 32.33 μs)

benchmarking unbound-generics/freshen eta term of size 200
time                 16.77 ms   (15.37 ms .. 18.61 ms)
                     0.960 R²   (0.932 R² .. 0.980 R²)
mean                 19.95 ms   (19.08 ms .. 20.63 ms)
std dev              1.796 ms   (1.271 ms .. 2.148 ms)
variance introduced by outliers: 39% (moderately inflated)

Benchmark benchmark-unbound-generics: FINISH
```