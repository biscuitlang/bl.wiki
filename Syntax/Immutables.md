Immutables or constants can be created with `:` operator. Initial values must be known in compile time and value of immutable cannot be changed later in code. Immutables will cause no allocation on stack.

Example:

```rust
<name> [type] : <value>;

Number s32 : 666;    // immutable with explicit type s32
Number : 666;        // type s32 is based on value '666'
```
