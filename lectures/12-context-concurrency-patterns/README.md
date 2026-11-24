
# Lecture 12 - Context and Concurrency Patterns

## Learning Outcomes

- Explain why cancellation and timeouts are important in concurrent applications
- Understand the purpose of the `context` package in Go
- Explain what the `context.Context` interface represents
- Create root contexts using `context.Background()` and `context.TODO()`
- Create cancelable contexts using `context.WithCancel()`
- Understand how cancellation propagates from parent contexts to child contexts
- Use `ctx.Done()` to detect cancellation
- Use `ctx.Err()` to determine why a context was canceled
- Distinguish between `context.Canceled` and `context.DeadlineExceeded`
- Explain why context cancellation is cooperative
- Understand the difference between deadlines and timeouts
- Create contexts using `context.WithTimeout()` and `context.WithDeadline()`
- Explain why the returned `cancel` function should normally be called
- Pass contexts between functions and goroutines
- Use `select` to respond to cancellation while waiting for channel operations
- Understand the purpose of worker pools
- Explain why creating unlimited goroutines can be problematic
- Implement a basic worker pool using goroutines and channels
- Distribute jobs among multiple workers using a shared channel
- Collect results from concurrent workers
- Use `sync.WaitGroup` to wait for workers to finish
- Understand when and how to close job and result channels
- Explain what a pipeline is in concurrent programming
- Build simple pipelines using channels
- Connect multiple processing stages using input and output channels
- Understand how channels provide backpressure
- Explain the fan-out concurrency pattern
- Explain the fan-in concurrency pattern
- Distinguish between worker pools, pipelines, fan-out, and fan-in
- Recognize situations where goroutine leaks can occur
- Use context cancellation to prevent blocked goroutines from running indefinitely
- Understand how concurrency patterns can be combined in real applications

## Key Ideas

### Context and Cancellation

- `context.Context` is an interface used to carry cancellation signals, deadlines, and request-scoped values across function boundaries
- Contexts help coordinate the lifetime of operations involving multiple functions or goroutines
- `context.Background()` returns an empty root context that is never canceled and has no deadline
- `context.TODO()` is used when it is not yet clear which context should be provided
- `context.WithCancel(parent)` creates a child context and returns a cancellation function
- Calling the returned `cancel()` function cancels the corresponding context
- Canceling a parent context also cancels its derived child contexts
- Canceling a child context does not cancel its parent
- Context cancellation is cooperative: Go does not automatically terminate goroutines when a context is canceled
- Goroutines must observe cancellation and stop their work when appropriate
- `ctx.Done()` returns a channel that is closed when the context is canceled
- Closing a channel allows multiple goroutines waiting on that channel to proceed
- `ctx.Err()` returns `nil` while the context is active
- After cancellation, `ctx.Err()` returns an error describing why the context was canceled
- `context.Canceled` indicates explicit cancellation or cancellation inherited from a parent
- `context.DeadlineExceeded` indicates that the context's deadline expired
- Once a context is canceled, it remains canceled permanently
- Context values are not modified in place; `context.WithValue()` creates a derived context
- Context cancellation state can change even though context value bindings are immutable
- Context values should be used for request-scoped metadata, not as general-purpose mutable storage
- Contexts are safe to share between multiple goroutines
- Context is not a replacement for `sync.Mutex` or `sync.WaitGroup`

### Deadlines and Timeouts

- A timeout defines the maximum duration allowed for an operation
- A deadline defines an absolute point in time when an operation should be canceled
- `context.WithTimeout(parent, duration)` creates a context that is automatically canceled after the specified duration
- `context.WithDeadline(parent, deadline)` creates a context that is automatically canceled at a specified time
- A child context cannot extend an earlier deadline imposed by its parent
- Contexts with deadlines are canceled automatically when their deadlines expire
- The returned `cancel` function should normally be called, even when using timeouts or deadlines
- Calling `cancel()` releases resources associated with the context
- `defer cancel()` is a common pattern for ensuring cleanup
- `select` can wait for either an operation to complete or a context to be canceled
- `time.Ticker` generates periodic events and can be used with `select` and `ctx.Done()`
- `time.Sleep()` does not automatically respond to context cancellation
- A context timeout does not forcibly interrupt arbitrary blocking functions
- Functions and APIs must support cancellation for timeouts to be effective
- HTTP requests and database queries are common examples of operations that benefit from context-based timeouts

### Worker Pools

- A worker pool consists of a limited number of goroutines that process jobs from a shared queue
- Worker pools help control concurrency and resource usage
- Creating one goroutine for every job is not always appropriate
- A worker pool typically uses a jobs channel to distribute work
- Multiple workers can receive jobs from the same channel
- Each value sent through a shared jobs channel is received by only one worker
- Workers commonly use `for job := range jobs` to continuously receive jobs
- A results channel can be used to collect completed work
- `sync.WaitGroup` can be used to wait until all workers have finished
- Closing the jobs channel indicates that no additional jobs will be sent
- A `range` loop over a channel terminates after the channel is closed and its buffered values have been received
- The results channel should be closed only after all workers have finished sending results
- Sending to a closed channel causes a runtime panic
- Results from concurrent workers may arrive in a different order from the original jobs
- Increasing the number of workers does not always improve performance
- The appropriate number of workers depends on the workload and available resources

### Pipelines

- A pipeline organizes processing into multiple stages
- Each stage receives data, performs an operation, and passes results to the next stage
- Channels can connect different stages of a pipeline
- Different pipeline stages can execute concurrently
- A pipeline stage may run in its own goroutine
- Pipeline stages commonly receive values using `range` over an input channel
- Each stage should normally close its output channel when it finishes sending values
- Pipelines can be used for data transformation, file processing, and request processing
- Backpressure occurs when a slower consumer limits the progress of a faster producer
- Unbuffered channels naturally provide backpressure by blocking sends until a receiver is ready
- Buffered channels allow a limited number of values to be queued
- Buffered channels do not eliminate backpressure when the buffer becomes full
- Pipeline stages must handle cancellation carefully to avoid blocked goroutines

### Fan-out and Fan-in

- Fan-out distributes work from one source to multiple concurrent workers
- Fan-out can improve throughput when independent jobs can be processed concurrently
- Multiple goroutines receiving from the same channel are a common implementation of fan-out
- Fan-in combines results from multiple concurrent producers into a single output
- Fan-in can be implemented by having multiple workers send results to a shared channel
- Fan-in can also merge multiple independent input channels into one output channel
- A worker pool commonly combines both fan-out and fan-in
- Fan-out and fan-in describe how work and data flow between concurrent operations
- Worker pools and pipelines are broader patterns that may use fan-out and fan-in
- `sync.WaitGroup` can help coordinate multiple producers before closing a merged output channel
- Fan-in does not guarantee the order in which results arrive
- Cancellation is important when consumers stop reading before all producers finish

### Common Concurrency Problems

- A goroutine leak occurs when a goroutine remains running or blocked longer than intended
- Goroutines blocked on channel operations can leak if no other goroutine can complete those operations
- A producer may become blocked if the consumer stops receiving values
- A consumer may become blocked indefinitely if it waits for values that will never arrive
- Using `select` with `ctx.Done()` allows channel operations to respond to cancellation
- Calling `cancel()` signals that work should stop but does not guarantee that goroutines have already finished
- `sync.WaitGroup` can be used to wait for goroutines to complete after cancellation
- Channels should be closed by the sending side or by a coordinator that knows all senders have finished
- Closing a channel is not required in every situation
- Contexts should generally be passed as the first argument to functions that need them
- Contexts should not normally be stored inside structs
- Well-designed concurrent applications consider cancellation, completion, errors, and resource limits

## Materials

- Lecture board links to be added

## References

### Context and Cancellation

- [Go Documentation: context Package](https://pkg.go.dev/context)
- [Go Blog: Go Concurrency Patterns - Context](https://go.dev/blog/context)
- [Go Blog: Contexts and Structs](https://go.dev/blog/context-and-structs)
- [Go Documentation: Canceling In-Progress Operations](https://go.dev/doc/database/cancel-operations)

### Channels and Concurrency

- [A Tour of Go: Channels](https://go.dev/tour/concurrency/2)
- [A Tour of Go: Buffered Channels](https://go.dev/tour/concurrency/3)
- [A Tour of Go: Range and Close](https://go.dev/tour/concurrency/4)
- [A Tour of Go: Select](https://go.dev/tour/concurrency/5)
- [Go Documentation: sync Package](https://pkg.go.dev/sync)

### Concurrency Patterns

- [Go Blog: Go Concurrency Patterns - Pipelines and Cancellation](https://go.dev/blog/pipelines)
- [Go Blog: Go Concurrency Patterns - Timing Out, Moving On](https://go.dev/blog/concurrency-timeouts)
- [Go Wiki: Bounding Resource Use](https://go.dev/wiki/BoundingResourceUse)
- [Go Wiki: Learn Concurrency](https://go.dev/wiki/LearnConcurrency)
