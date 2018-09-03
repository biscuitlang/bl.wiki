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

## #run 
#### since 0.3.2

Execute function in compile time. Methods called only in compile time will not be included into final binary produced by compiler. Result of function call (if there is one) will be replaced with propper constant in runtime.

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

##sizeof

    Get size of entity in bytes.

```rust... a : = sizeof(s32);
...

```
