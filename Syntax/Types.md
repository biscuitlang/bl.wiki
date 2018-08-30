## Fundamental types
##### since: 0.3.1

Basic data types integrated into compiler.

| Name | Size | Value           |
|------|------|-----------------|
| char | 1B   | character |
| s8   | 1B   | signed number   |
| s16  | 2B   | signed number   |
| s32  | 4B   | signed number   |
| s64  | 8B   | signed number   |
| u8   | 1B   | unsigned number |
| u16  | 2B   | unsigned number |
| u32  | 4B   | unsigned number |
| u64  | 8B   | unsigned number |
| f32  | 4B   | floating-point number |
| f64  | 8B   | floating-point number |
| string | 8B   | pointer to string |
| bool | 1b   | true/false |
| size_t | arch-depend (4/8B)   | unsigned number |

## Pointer types
##### since: 0.3.1

Pointer types keeps similar syntax to C.

Example:
	
```rust
...
data := 666;
data_ptr *s32 := &data; // taking pointer to 'data'
data_ptr2 := &data;     // taking pointer to 'data'
data_copy := *data_ptr; // dereferencing of 'data_ptr' pointer
data_ptr = null;        // setting 'data_ptr' to null
...
```

## Array types 
##### since: 0.3.2

Arrays can be declared with number of elements after type name `<typename> [N]`. Only one dimensional arrays are supported for now.
Array size is bound to the array reference and can be accessed via `some_array.count` (this does not affect total size of array object, 
arrays keeps same size like C arrays).

Example:

```rust
...
arr s32[666];

i := 0;
while i < arr.count {
  arr[i] = i;
  i = i + 1;
}
...
```

## Cast
##### since: 0.3.1

Type casting is similar to C except we must introduce destination type with `cast` keyword (`cast(<type>) <expression>`).

```rust
Foo : struct {
  i s32
};

Bar : struct {
  j s32
};

main : fn () s32 {
  foo Foo;
  bar_ptr := cast(*Bar) &foo;
  bar_ptr->j = 10;
  return 0;
};
```

Compiler will create implicit casts between following types: 
- `s8, s16, s32, s64, u8, u16, u32, u64, size_t`
- `*void` vs any pointer type
- `*char` vs `string` (this is temporary solution, will be replaced in future)


