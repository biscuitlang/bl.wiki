## #load

Load script from file. Multiple loads of same file is ignored (file will be loaded and included into assembly once).

```rust
#load "libc.bl"
```

## #link

Add shared library.

```rust
#link "SDL2"
```

## #extern
#### since 0.3.1

External declaration.

## #run 
#### since 0.3.2

Execute function in compile time. Methods called only in compile time will not be included into final binary produced by compiler. 
Result of function call (if there is one) will be replaced with propper constant in runtime. Methods called in compile time
cannot take arguments (for now) and can return only fundamental types `void, u8, u16, u32, u64, s8, s16, s32, s64, size_t, char`.
Returning pointers to any data does not make sense here because any allocation done in compile time does not exist in runtime later.
```rust
#load "libc.bl"

test : fn () {
  puts("hello");
};

main : fn () s32 {
  #run test();
  return EXIT_SUCCESS;
};
```


## sizeof

Get size of entity in bytes.

```rust
... 
a := sizeof(s32);
...

```

## assert
#### since 0.3.2

Interrupt execution when expression is false.

```rust
assert(<expression>);
```

## abort
#### since 0.3.2

Interrupt execution.

```rust
abort();
```

## exit
#### since 0.3.2

Exit application.

```rust
exit(<state>);
```
