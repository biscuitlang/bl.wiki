Enums can be used for grouping constants into one explicit namespace. 
All constants grouped in enum must be constants of the same type. Currently only integer types are supported for enums (`size_t, s8, s16, s32, s64, u8, u16, u32, u64`). When base type of an enum is not specified explicitly, `s32` will be used by default.


Example:

	<name> [type] : <value>; 	// immutable declaration
	
	Enum enum s32 : enum s32 {
	  A,      // A = 0
	  B = 10, // B = 10
	  C,      // C = 11
	  D = 20  // D = 20
	};

	Enum : enum {
	  A,      // A = 0
	  B = 10, // B = 10
	  C,      // C = 11
	  D = 20  // D = 20
	};
	
	
	// Usage:
	
	main : fn () s32 {
	  Enum.A; // All varaints of enum are inside namespace 'Enum'
	  Enum.B;
	  return 0;
	};
