# Benchmarks

## Benchmark command and results

```
go test -bench=. -benchmem

goos: darwin
goarch: arm64
pkg: github.com/aaronriekenberg/gsm
cpu: Apple M2
BenchmarkSyncMapParallelLoad-8          	776396464	         1.431 ns/op	       0 B/op	       0 allocs/op
BenchmarkGenericSyncMapParallelLoad-8   	743894642	         1.615 ns/op	       0 B/op	       0 allocs/op
BenchmarkRWMutexMapParallelLoad-8       	11736495	        97.11 ns/op	      63 B/op	       1 allocs/op
```

## Analysis of Parallel Tests

1. `gsm.GenericSyncMap.Load()` adds 0.2 nanoseconds overhead vs `sync.Map.Load()` for type conversion, this is very tiny.
1. `sync.RWMutex.RLock()` and standard go map are 60x slower than `gsm.GenericSyncMap` and `sync.Map` (97 ns/op vs 1.6 ns/op). 
1. `sync.RWMutex.RLock()` and standard go map does 1 allocation per operation.
1. `gsm.GenericSyncMap.Load()` and `sync.Map.Load()` both do 0 allocations.
