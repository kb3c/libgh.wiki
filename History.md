The history of libGH.

libGH was initially implemented (or intended to be implemented) as a lowlevel toolkit component constituent of a larger modular development kit paradigm.

Originally named psktSDK, or polarysekt's Software Development Kit, the library was essentially a set of wrappers for Windows(R) programming. Initially oriented exclusively towards C++ development, the initial push wasn't to be as fast and lightweight as possible, more just simpler than reprogramming the interfaces and without having to use any proprietary libraries which might involve cumbersome runtime requirements.

As UNIX compatibility became more imperative, specifically under the X.org X11 interface, the library slowly emerged as a multiplatform solution.

Continuing on this wide implementation, the library was then expanded to incorporate the console display, especially when used over low-bandwidth networked connections where an X server would not fly.