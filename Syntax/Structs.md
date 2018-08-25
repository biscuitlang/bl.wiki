Structures are same like in C for example, they are also immutable with type `struct {[members]}`.

Example:

	<name> [type] : <value>; 	// immutable declaration
	
	Foo struct {s32, u8} : struct {
	  foo s32,
	  bar u8
	};
	
	Foo : struct {
	  foo s32,
	  bar u8
    };
