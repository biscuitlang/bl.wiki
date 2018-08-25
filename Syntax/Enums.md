Enums can be used for grouping constants into one explicit namespace.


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
