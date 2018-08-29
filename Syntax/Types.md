## Fundamental types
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

## Array types (since 0.3.2)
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


