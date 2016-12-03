> /*** DEBUGGING ***/
> #  ifndef NDEBUG
> #    define ghDBGprintf(...)		gh_printf( __VA_ARGS__ )
> #    ifdef GHDBG_VERBOSE
> #      define ghDBGVRBprintf(...)	gh_printf( __VA_ARGS__ )
> #    else
> #      define ghDBGVRBprintf(...)	((void)0)
> #    endif
> #  else
> #    define ghDBGprintf(...)	((void)0)
> #    define ghDBGVRBprintf(...)	((void)0)
> #  endif

> #define ghDpf		ghDBGprintf
> #define ghDVpf		ghDBGVRBprintf