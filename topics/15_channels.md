# 15 — Channels

## What is a channel?

A channel is a typed conduit for sending values between goroutines. It's Go's primary way to communicate between concurrent code.

## Creating a channel

```go
ch := make(chan string)          // unbuffered channel of strings
ch := make(chan struct{}, 5)     // buffered channel with capacity 5
```

## Sending and receiving

```go
ch <- "hello"     // send a value into the channel
msg := <-ch       // receive a value from the channel
```

## Unbuffered channels

A send blocks until another goroutine receives, and vice versa. They synchronize the two goroutines:

```go
ch := make(chan string)

go func() {
    ch <- "done"    // blocks until someone reads
}()

result := <-ch      // blocks until someone sends
```

## Buffered channels

Can hold N values before blocking. Sends only block when the buffer is full:

```go
ch := make(chan struct{}, 5)

ch <- struct{}{}   // doesn't block (buffer has space)
ch <- struct{}{}   // still fine
// ... fills up to 5, then blocks
```

## Direction-restricted channels

Function parameters can restrict channel direction:

```go
func producer(out chan<- string) {   // can only send
    out <- "data"
}

func consumer(in <-chan string) {    // can only receive
    msg := <-in
}
```

## Closing a channel

```go
close(ch)
```

After closing:
- Sends panic
- Receives return the zero value immediately

Check if a channel is closed:

```go
value, ok := <-ch
if !ok {
    // channel is closed
}
```

## Ranging over a channel

```go
for msg := range ch {
    fmt.Println(msg)
}
// loop exits when ch is closed
```

## Channels in your codebase

The semaphore pattern uses a buffered channel:

```go
sem := make(chan struct{}, threads)
sem <- struct{}{}    // acquire slot (blocks if full)
<-sem                // release slot
```

This is covered more in Topic 17.
