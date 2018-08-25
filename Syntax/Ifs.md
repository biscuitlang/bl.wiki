Example:

	if <expression> { 
	  ...
    } else {
	  ...
	}
	
	main : fn () s32 {
      a := 10;
	  
	  if a > 0 {
	    return a;
	  }
	  
	  return 0;
	};
