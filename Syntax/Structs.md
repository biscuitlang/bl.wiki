Structures are same like in C for example, they are also immutable with type `struct {[members]}`.

Example:

```rust
<name> [type] : <value>; 	// immutable declaration

Foo struct {s32, u8} : struct {
  foo s32,
  bar u8
};

Foo : struct {
  foo s32,
  bar u8
};
```

Structures can be initialized by inline initializer `<type> { .<member> = <expr>, ... }`. All
members of the structure must be initialized.

```rust
Foo struct {
  i s32,
  j s32
};

foo := Foo { .i = 10, .j = 20 };
```
