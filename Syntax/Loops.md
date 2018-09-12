## Loops
##### since: 0.3.2
Biscuit has only one construct used for loops introduced with keyword `loop`. Loops can be interrupted with `break` and rest of the body can be skipped with `continue`.

Examples:

```rust
// representation of 'endless' loop
loop {
  // do something amazing here
}

// conditional loop
i := 0;
loop i < 10 {
  i = i + 1;
}

// 'for' loop with classical C-like syntax
// loop [declaration]; [condition]; [increment] {}
loop i := 0; i < 10; i = i + 1 {
  // do something amazing here
}
```

