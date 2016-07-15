Error handling is performed by the functions error, waserror, nexterror and poperror

The proc structure, accessed by externup() contains an array of Label structures (errlab), which is used
to catch errors called through the error() function.

Use
This example shows how these functions are used:

    Proc *up = externup();		// Get the Proc structure (must be called 'up')
    
    if (waserror()) {		// save this location as an error handler
      ... error handling ...	// waserror returns 0 when it's called, and 1 if
     				// it 'returns' again via the Label
      nexterror();			// optionally call the next handler in errlab
    }
    ... code that might call error() ...
    
    poperror();			// Remove the local handler