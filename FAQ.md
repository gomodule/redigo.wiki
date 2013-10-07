#### How do I call a command with a space in the name?

Some Redis command names contain a space. Use the full name with the space as
the first argument to the connection Send and Do methods:

```go
    _, err := conn.Do("CONFIG SET", "loglevel", "warning")
```