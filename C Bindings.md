The Biscuit code can use any libraries written in C with propper interface implemented. Basic api implemantations provides C functions in libc.bl interface. External functions can be declared with `#extern` key word like this: 

`<name> <type> : #extern;`

Example of declaration and calling an external function:

```rust
/* function from standard C runtime (linked by default) */
puts fn (string) : #extern;
puts : fn (msg string) #extern; // also valid

/* call puts like a normal function */
main : fn () s32 {
  puts("hello!");
  return 0;
};

/*
 * #link preprocessor directive tells to the compiler which libraries 
 * must be linked by linker later. This is kind of temporary solution 
 * for now. Here we use -lSDL2 flag passed to ld on unix platforms.
 */
#link "SDL2" 

/* external function in SDL2 shared library. */
SDL_Init fn (u32) s32 : #extern;

/* call SDL_Init like a normal function */
main : fn () s32 {
  SDL_Init();
  return 0;
};
```
