Immutables or constants can be created with `:` operator. Initial values must be known in compile time and value of immutable cannot be changed later in code. Immutables will cause no allocation on stack.

Example:

	<name> <type>;              // mutable declaration
	<name> [type] := <value>;   // mutable declaration
	
	Number s32 : 666;    // immutable with explicit type s32
	Number : 666;        // type s32 is based on value '666'
