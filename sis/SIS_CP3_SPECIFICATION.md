# SIS Project - Checkpoint 3 Specification

**Course:** Golang Application Development  
**Checkpoint:** 3 - Application Integration  
**Points:** 5  
**Project type:** Individual cumulative project

## 1. Overview

Checkpoint 3 is the final stage of the SIS project.

In Checkpoint 1, you developed a synchronous, in-memory Go application that creates, validates, stores, and processes domain-specific tasks.

In Checkpoint 2, you extended the application with concurrent processing using a worker pool, a bounded task queue, and appropriate synchronization.

In Checkpoint 3,
you will extend your existing concurrent task-processing application with:

- an HTTP API using `net/http`;
- context-based cancellation and timeouts;
- graceful application shutdown;
- automated tests for the integrated application.

All requirements from Checkpoints 1 and 2 remain applicable unless explicitly modified in this specification.

You may refactor your existing implementation, but the application must continue using the domain-specific processing logic, worker pool, and bounded task queue developed in previous checkpoints.

As before, there is **no required project template, package structure, function signature, or architecture**.

## 2. HTTP API

Implement a minimal HTTP API using Go's standard `net/http` package.

The API must provide at least two operations.

### 2.1. Create Task

```http
POST /tasks
```

The endpoint must:

1. Accept domain-specific input as JSON.
2. Validate the input.
3. Create a task with a unique identifier.
4. Submit the task to the existing worker pool.
5. Return the task identifier and its current state without waiting for processing to finish.

Example response (Text Analyzer application):

```http
HTTP/1.1 202 Accepted
Content-Type: application/json
```

Your JSON request and response structures may be different. You are free to choose any reasonable JSON format.

```json
{
  "id": "task-123",
  "status": "queued"
}
```

### 2.2. Retrieve Task

```http
GET /tasks/{id}
```

The endpoint must return the task's current state and processing result, if available.

Example response:

```json
{
  "id": "task-123",
  "status": "completed",
  "result": {
    "words": 3,
    "characters": 14
  }
}
```

Endpoint names and JSON structures may differ depending on your domain.

### 2.3. HTTP Requirements

Your API must:

- use appropriate HTTP methods and status codes;
- return meaningful errors for invalid input and nonexistent tasks;
- handle malformed JSON requests;
- correctly handle a full task queue;
- support concurrent HTTP requests safely;
- preserve asynchronous processing through the existing worker pool.

HTTP handlers must not process tasks synchronously or bypass the worker pool.

## 3. Context Cancellation and Timeouts

Implement meaningful context-based cancellation and timeout handling using Go's `context` package.

Your application must:

1. Propagate contexts to operations that may need cancellation.
2. Support cancellation of at least one meaningful operation.
3. Implement at least one operation with a timeout using `context.WithTimeout` or an equivalent context deadline.
4. Correctly handle cancellation and deadline expiration.
5. Ensure canceled or timed-out operations do not leave inconsistent task states or introduce goroutine leaks.

You may implement cancellation and timeouts for task submission, task processing, or another appropriate operation.

**Important:** An HTTP request context must not unintentionally cancel a background task that has already been accepted for asynchronous processing.

If task processing is canceled or times out, the task must not be incorrectly marked as successfully completed.

Simply creating a context without using its cancellation behavior does not satisfy this requirement.

## 4. Graceful Shutdown

Implement graceful shutdown of the HTTP server and worker pool.

When shutdown is initiated, the application must:

1. Stop accepting new task submissions.
2. Stop the HTTP server gracefully.
3. Allow previously accepted tasks to finish during normal shutdown.
4. Terminate worker goroutines correctly.
5. Wait for the relevant components to finish before exiting.
6. Use a timeout to prevent indefinite waiting during shutdown.

Shutdown must not cause data races, deadlocks, or channel panics.

If the shutdown deadline expires, the application must handle and report the timeout appropriately. Completion of all accepted tasks is not guaranteed in this case.

You may choose how shutdown is initiated and coordinated.

## 5. Automated Tests

Extend the existing tests using Go's standard `testing` package.

All tests from previous checkpoints must continue to pass.

Your new tests must cover, at minimum:

1. Successful task creation through HTTP.
2. Invalid input and malformed JSON.
3. Successful retrieval of an existing task.
4. Retrieval of a nonexistent task.
5. Correct HTTP status codes and response data.
6. HTTP integration with asynchronous task processing.
7. Safe handling of concurrent HTTP requests.
8. Correct handling of a full task queue.
9. Context cancellation behavior.
10. Timeout behavior.
11. Graceful shutdown and worker termination.
12. Rejection of task submissions after shutdown begins.

You may use `net/http/httptest` for HTTP tests.

Tests must verify expected behavior rather than merely execute code.

Avoid relying on arbitrary `time.Sleep` calls to synchronize concurrent tests.

There is no mandatory code coverage percentage.

## 6. Technical Requirements

Your repository must:

- remain a valid Go module;
- preserve all required functionality from previous checkpoints;
- use `net/http` for the HTTP API;
- use appropriate context cancellation and timeout mechanisms;
- implement graceful shutdown;
- handle expected errors without using `panic`;
- contain automated tests;
- be formatted with `gofmt`;
- pass `go vet ./...`;
- pass `go test ./...`;
- pass `go test -race ./...`.

External HTTP frameworks, databases, message brokers, and persistent storage are not required.

## 7. README Documentation

Update your README to include:

1. Instructions for building and running the application.
2. Available HTTP endpoints with example requests and responses.
3. A brief explanation of how the HTTP API interacts with the worker pool.
4. How cancellation and timeouts are handled.
5. How graceful shutdown works.
6. Instructions for running automated tests.

The documentation should be sufficient for another developer to run and understand your application.

## 8. Submission and Individual Code Defense

Continue using your individual GitHub repository from previous checkpoints.

Submit the repository link and the corresponding commit link or tag through Microsoft Teams before the announced deadline.

The submitted version is the version evaluated during the defense. Changes made after the deadline may not be considered.

Each checkpoint includes a short individual code defense.

There is no presentation and no slides.

During the defense, you may be asked to:

- explain how an HTTP request is handled by your application;
- explain how HTTP handlers interact with the worker pool;
- justify your use of contexts and timeouts;
- explain how graceful shutdown works;
- identify possible correctness or concurrency problems;
- explain a selected part of your implementation or discuss an alternative.

Questions will be based primarily on your submitted code.

### Assessment

Maximum: **5 points**

- Implementation and functional correctness: up to **2.5 points**
- Individual code defense: up to **2.5 points**

**The individual code defense is mandatory. If you submit the checkpoint but do not complete the defense, you receive 0/5 for that checkpoint.**

---

## 9. Final Verification

Before submission, run:

```bash
gofmt -l .
go vet ./...
go test ./...
go test -race ./...
```

`gofmt -l .` should produce no output.

All other commands must complete successfully.

**The goal of Checkpoint 3 is to integrate your existing concurrent Go application with an HTTP interface, context management, and graceful shutdown while maintaining correctness and reliability.**
