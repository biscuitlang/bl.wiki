## Loop
Simple loop without explicit break expression (can be used like replacment for well known `while true {}`.

Example:

```rust
...
i := 0;
loop {
  if i > 10 { 
    break;  // break loop here
  } else {
    i = i + 1;
    continue; // not necessary
  }
};
```

## While

Example:

```rust
...
i := 0;
while i > 10 {
  i = i + 1;
}
```

