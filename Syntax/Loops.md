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

## For
##### since: 0.3.2

For loops in Biscuit has following syntax: 

`for <iter> in <from_expr> .. <to_expr> [by <step_expr>] {}`.

Example:

```rust
...
// iterates from 0 to 9 by 1
for i in 0 .. 10 {
  // use i
}

// iterates from 0 to 9 by 2
for i in 0 .. 10 by 2 {
  // use i
}
...
```
