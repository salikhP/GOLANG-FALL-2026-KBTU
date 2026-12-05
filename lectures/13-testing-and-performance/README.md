# Lecture 13 - Testing and Performance

## Learning Outcomes

- Understand the purpose of automated testing in software development
- Write and execute unit tests using the `testing` package
- Understand Go's test file and function naming conventions
- Report test failures using `t.Error`, `t.Errorf`, `t.Fatal`, and `t.Fatalf`
- Organize multiple test cases using table-driven tests
- Create named subtests using `t.Run`
- Understand what a data race is and why it is dangerous
- Detect data races using Go's built-in race detector
- Understand the limitations of race detection
- Explain the purpose of fuzz testing
- Define seed inputs and properties for fuzz tests
- Write and execute basic fuzz tests
- Understand the difference between testing, benchmarking, and profiling
- Write and execute benchmarks using `testing.B`
- Interpret benchmark results, including `ns/op`, `B/op`, and `allocs/op`
- Understand the purpose of CPU and memory profiling
- Collect and inspect basic profiles using `pprof`
- Understand the importance of measuring performance before optimizing code

## Key Ideas

> **Note:** You are not expected to memorize every command, profiling
> metric, or internal detail of the testing tools. The main goal is to
> understand the purpose of each tool, know when to use it, and be able
> to write basic tests.
>
> Unit tests, table-driven tests, and race detection are the core
> practical topics of this lecture. Fuzzing, benchmarking, and profiling
> are introductory topics that you are encouraged to explore independently (these topics will not be assessed in the midterm or final exams).


### Unit and Table-Driven Tests

- Automated tests verify that code behaves as expected without requiring manual execution of each scenario
- A unit test typically verifies a small, isolated piece of functionality
- Go provides a built-in `testing` package for writing tests, benchmarks, and fuzz tests
- Test files must end with `_test.go`
- Test functions follow the naming convention `TestXxx` and accept a `*testing.T` parameter
- A typical unit test compares the actual result with the expected result
- `t.Error` and `t.Errorf` mark a test as failed but allow its execution to continue
- `t.Fatal` and `t.Fatalf` mark a test as failed and immediately stop the current test's execution
- `go test` executes tests in the current package
- `go test ./...` executes tests in the current package and its subpackages
- `go test -v` displays detailed test execution results
- `go test -run` allows specific tests to be selected using a regular expression
- Tests should cover normal cases, edge cases, and invalid inputs where applicable
- Table-driven tests organize multiple test cases into a collection, typically a slice of structs
- Each test case can contain a name, input values, and expected results
- Table-driven tests reduce code duplication and make adding new test cases easier
- `t.Run` creates named subtests and helps identify which test cases fail
- Passing tests increase confidence in code correctness but do not guarantee the absence of bugs

### Race Detection

- A data race occurs when goroutines access the same memory location without proper synchronization, and at least one access is a write
- Concurrent execution does not guarantee a predictable order of operations
- Operations such as `counter++` are not atomic
- A concurrent program may produce correct results even when it contains data races
- `sync.WaitGroup` waits for goroutines to finish but does not protect shared data from concurrent access
- Synchronization mechanisms such as `sync.Mutex` can prevent data races when used correctly
- Go provides a built-in race detector
- `go test -race` executes tests with race detection enabled
- `go run -race` executes an application with race detection enabled
- The race detector reports conflicting memory accesses and provides information about the goroutines involved
- Race detection can only discover data races in code paths that are actually executed
- The absence of reported data races does not guarantee that a program is free of concurrency-related bugs
- Race detection introduces additional execution time and memory overhead

### Fuzzing

- Fuzzing is an automated testing technique that explores different inputs to discover unexpected failures
- Traditional unit tests typically use predefined inputs and expected results
- Fuzz tests allow Go to generate and mutate inputs automatically
- Fuzz test functions follow the naming convention `FuzzXxx` and accept a `*testing.F` parameter
- `f.Add` registers initial inputs called seeds
- `f.Fuzz` defines the function that is executed with generated inputs
- Fuzz tests often verify properties that should hold for all valid inputs
- A property is a rule or condition that should remain true regardless of the specific input
- Fuzzing is particularly useful for discovering crashes, edge cases, and input-handling problems
- `go test -fuzz=FuzzFunctionName` starts a fuzzing session
- `-fuzztime` limits how long a fuzzing session runs
- Go can save inputs that cause failures so that they can be reproduced in future test runs
- Fuzzing complements traditional unit tests rather than replacing them

### Benchmarks

- Benchmarks measure the performance of a particular function or operation
- Benchmark functions follow the naming convention `BenchmarkXxx` and accept a `*testing.B` parameter
- The benchmarking framework determines how many iterations are needed to obtain useful measurements
- The traditional benchmarking pattern uses a loop controlled by `b.N`
- `go test -bench=.` executes all benchmarks in the current package
- `go test -bench=. -benchmem` also reports memory allocation statistics
- `go test -run='^$' -bench=.` executes benchmarks without running regular tests
- `ns/op` represents the average execution time in nanoseconds per operation
- `B/op` represents the average number of bytes allocated per operation
- `allocs/op` represents the average number of memory allocations per operation
- Lower benchmark values generally indicate better performance for the measured operation
- Benchmark results depend on hardware, input data, Go version, and execution conditions
- Benchmarks should use representative inputs and measure equivalent operations when comparing implementations
- Microbenchmarks do not necessarily reflect the performance of an entire application

### Basic Profiling

- Profiling helps identify where an application spends computational resources
- Benchmarks measure how expensive an operation is, while profiling helps explain where that cost originates
- CPU profiling helps identify functions that consume CPU time
- Memory profiling helps identify memory allocation patterns and memory-intensive parts of an application
- Go provides built-in profiling support and the `pprof` analysis tool
- The `-cpuprofile` flag collects CPU profiling data
- The `-memprofile` flag collects memory profiling data
- `go tool pprof` is used to inspect collected profiling data
- The `top` command displays functions with the highest measured resource consumption
- `flat` represents the cost attributed directly to a function
- `cum` represents the cumulative cost of a function, including functions it calls
- High resource consumption does not automatically mean that a function is inefficient
- Performance optimization should be based on measurements rather than assumptions
- A typical optimization process consists of measuring performance, identifying a bottleneck, optimizing the code, and measuring again

## Materials

- [Lecture board: Group 1](./Lecture-13-G1.pdf)
- [Lecture board: Group 2](./Lecture-13-G2.pdf)

## References

- [Go Documentation: Tutorial - Add a test](https://go.dev/doc/tutorial/add-a-test)
- [Go Documentation: testing package](https://pkg.go.dev/testing)
- [Go Documentation: go test command](https://pkg.go.dev/cmd/go#hdr-Test_packages)
- [Go Wiki: Table Driven Tests](https://go.dev/wiki/TableDrivenTests)
- [Go Blog: Using Subtests and Sub-benchmarks](https://go.dev/blog/subtests)
- [Go Documentation: Data Race Detector](https://go.dev/doc/articles/race_detector)
- [Go Documentation: The Go Memory Model](https://go.dev/ref/mem)
- [Go Documentation: Tutorial - Getting started with fuzzing](https://go.dev/doc/tutorial/fuzz)
- [Go Documentation: Go Fuzzing](https://go.dev/doc/security/fuzz/)
- [Go Documentation: Benchmarks](https://pkg.go.dev/testing#hdr-Benchmarks)
- [Go Documentation: runtime/pprof package](https://pkg.go.dev/runtime/pprof)
- [Go Documentation: Diagnostics](https://go.dev/doc/diagnostics)
- [Go Blog: Profiling Go Programs](https://go.dev/blog/pprof)
