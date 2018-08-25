## Comments

	// this is line comment
	/* this
	   is
	   multiline
	   comment */

## Base rules
Declarations and mutability.
		
	<name> <type>;              // mutable declaration
	<name> [type] := <value>;   // mutable declaration
	<name> [type] : <value>;    // immutable declaration

Mutability of declared entity is described by binding symbols after declaration type. Type is optional in case we specify value.

Examples:
		
	// simple variables
	foo i32;            // declare mutable integer
	foo i32 := 0;       // declare and initialize to 0
	foo i32 : 20; 	    // declare immutable constant
	foo : 20;           // same like previous

	// struct
	Foo : struct {
	  i i32,
	  j i32
	};

	// function
	main : fn () i32 {
	};
