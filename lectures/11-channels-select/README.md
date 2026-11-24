# Lecture 11 - Channels and Select

## Learning Outcomes

- Explain why channels are used for communication between goroutines
- Create channels using `make`
- Send and receive values using the `<-` operator
- Understand how channel operations can block goroutines
- Explain how channels can synchronize goroutines
- Distinguish between buffered and unbuffered channels
- Understand how channel capacity affects sending and receiving
- Recognize situations that can lead to deadlocks
- Close channels using `close`
- Explain channel ownership and who should close a channel
- Receive values from closed channels
- Use the comma-ok idiom to detect closed channels
- Iterate over channels using `range`
- Use `select` to handle multiple channel operations
- Understand how `select` chooses between ready cases
- Use `default` for non-blocking channel operations
- Implement timeouts using `time.After`
- Explain what backpressure means in concurrent systems
- Understand how buffered channels provide backpressure
- Use `select` to avoid blocking when a channel is full

## Key Ideas

### Channel Semantics

- Channels allow goroutines to communicate by sending and receiving values
- Channels can transfer data and synchronize concurrent operations
- A channel is created using `make`, for example `ch := make(chan int)`
- Channels are typed, meaning they can only transfer values of their declared element type
- The `<-` operator is used for both sending and receiving
- `ch <- value` sends a value into a channel
- `value := <-ch` receives a value from a channel
- A channel operation may block the current goroutine until it can proceed
- Channels do not automatically create goroutines
- Using a channel does not always require multiple goroutines

### Buffered vs. Unbuffered Channels

- An unbuffered channel is created using `make(chan int)` and has a capacity of zero
- Sending to an unbuffered channel blocks until a receiver is ready
- Receiving from an unbuffered channel blocks until a sender is ready
- Unbuffered channels synchronize senders and receivers through direct communication
- A buffered channel is created using a capacity, for example `make(chan int, 3)`
- Buffered channels can temporarily store values without requiring an immediately ready receiver
- Sending to a buffered channel blocks when the buffer is full
- Receiving from a buffered channel blocks when the buffer is empty
- Values stored in a channel are received in the order they were sent
- Channel capacity determines how many values can be buffered, not how many values can be sent in total
- A deadlock can occur when goroutines are blocked and no operation can make progress
- Buffered channels can reduce waiting between producers and consumers, but do not eliminate the possibility of deadlocks

### Closing and Ownership

- `close(ch)` indicates that no more values will be sent through a channel
- Closing a channel does not discard values already stored in its buffer
- Sending to a closed channel causes a runtime panic
- Closing an already closed channel causes a runtime panic
- Receiving from a closed and empty channel returns the zero value of its element type immediately
- The comma-ok form `value, ok := <-ch` can distinguish a received value from a closed and empty channel
- When `ok` is `false`, the channel is closed and no buffered values remain
- `for value := range ch` receives values until the channel is closed and drained
- The sender, or the goroutine coordinating multiple senders, should generally be responsible for closing the channel
- A receiver should not close a channel when other goroutines may still send values
- Not every channel needs to be closed; closing is mainly useful when receivers need to know that no more values will arrive
- Closing a channel does not automatically terminate goroutines that use it

### Select

- `select` allows a goroutine to wait for multiple channel operations
- Each `case` in a `select` statement represents a send or receive operation
- A `select` statement without `default` blocks until at least one case can proceed
- If multiple cases are ready, Go chooses one using a uniform pseudo-random selection
- The order of cases does not determine their priority
- A `select` statement can handle both sending and receiving operations
- The `default` case executes immediately if no channel operation is ready
- Adding `default` makes the `select` statement non-blocking
- A ready channel operation takes precedence over `default`
- `time.After(duration)` returns a channel that becomes ready after the specified duration
- `time.After` can be used with `select` to implement timeouts
- Adding `default` to a timeout-based `select` prevents it from waiting when no channel operation is immediately ready
- Repeatedly executing a non-blocking `select` inside a loop without waiting can cause busy waiting and unnecessary CPU usage

### Backpressure

- Backpressure occurs when a producer must slow down because a consumer cannot process data quickly enough
- A producer generates values or jobs, while a consumer receives and processes them
- If producers continuously generate work faster than consumers can process it, pending work can accumulate
- Buffered channels provide a limited queue between producers and consumers
- When a buffered channel becomes full, further sends block until space becomes available
- This blocking behavior provides natural backpressure by slowing down the producer
- Increasing channel capacity allows more values to be queued, but does not make a slow consumer process them faster
- `select` with `default` can be used to reject or skip work instead of blocking when a channel cannot accept it
- Whether to block, reject, or drop work depends on the requirements of the application
- Backpressure helps prevent unbounded accumulation of work and excessive resource consumption

## Materials

- Lecture board: Group 1 (to be added)
- Lecture board: Group 2 (to be added)

## References

- [A Tour of Go: Channels](https://go.dev/tour/concurrency/2)
- [A Tour of Go: Buffered Channels](https://go.dev/tour/concurrency/3)
- [A Tour of Go: Range and Close](https://go.dev/tour/concurrency/4)
- [A Tour of Go: Select](https://go.dev/tour/concurrency/5)
- [A Tour of Go: Default Selection](https://go.dev/tour/concurrency/6)
- [Go Specification: Channel Types](https://go.dev/ref/spec#Channel_types)
- [Go Specification: Send Statements](https://go.dev/ref/spec#Send_statements)
- [Go Specification: Receive Operator](https://go.dev/ref/spec#Receive_operator)
- [Go Specification: Select Statements](https://go.dev/ref/spec#Select_statements)
- [Go Specification: Close](https://go.dev/ref/spec#Close)
- [Go Standard Library: time.After](https://pkg.go.dev/time#After)
- [Go Blog: Go Concurrency Patterns - Pipelines and Cancellation](https://go.dev/blog/pipelines)
