# ghERROR

```c
typedef enum t_ghERROR {
	ghERR_GENERIC = INT_MIN,
	ghERR_UNIMPLEMENTED,		// Function or PLATFORM unimplemented
	ghERR_OOM,							// Out of Memory
	ghERR_ALREADY_INIT,			// libGH already initialized
	ghERR_ARG_INVALID,			// Specified ARGUMENT not valid
	ghERR_OBJ_INVALID,			// Specified OBJECT not valid
	ghERR_OBJ_NOT_INIT,			// Object not yet initialized
	ghERR_OBJ_REINIT,				// Attempt to RE-INIT object
	ghERR_LIB_NOT_INIT,			// libGH not yet initialized
	ghERR_X11_DISP_INVALID,
	ghERR_NONE = 0
} ghERROR;

typedef ghERROR ghERR;								// Shorten ghERROR
```