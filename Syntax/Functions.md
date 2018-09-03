## Declaration
Functions are special case of immutable declaration with type `fn ([args]) [return type]`. Return type of the function is also optional as the function arguments, when we don't specify return type `void` will be used implicitly.

Example:

```rust
<name> [type] : <value>; 	// immutable declaration

// function declaration with explicit type after name
add fn (s32, s32) s32 : fn (a s32, b s32) s32 {
  return a + b; 
};

// same as previous
add : fn (a s32, b s32) s32 {
  return a + b; 
};
```
		
## Function pointers
Functions can be passed by function pointers like in C language. Declaration of function pointer type keeps same syntax as a function declaration.

Example:

```rust
main : fn () s32 {
  add : fn (a s32, b s32) s32 {
    return a + b;
  };

  mul : fn (a s32, b s32) s32 {
    return a * b;
  };
  
  // local variable
  op *fn (s32, s32) s32 := null;

  op = &add; // take pointer to 'add' local function
  a := op(1, 2);

  op = &mul; // take pointer to 'mul' local function
  b := op(1, 2);
  return 0;
};
```

## Compile-time function
Calling functions in compile time is possible with `#run` preprocesor (more information [here](https://github.com/travisdoor/bl/wiki/Buildins))
