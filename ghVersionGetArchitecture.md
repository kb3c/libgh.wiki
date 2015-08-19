`char* ghVersionGetArchitecture( void )`

**Description**

Return a string containing the architecture of this build of libgh.

Possible Architectures Include:

* x86_32
* x86_64
* armv7a

**NOTE:** This function creates a new string which should be properly destroyed after use.

**See Also:**

[ghVersionGetMajor](ghVersionGetMajor), [ghVersionGetMinor](ghVersionGetMinor), [ghVersionGetRevision](ghVersionGetRevision), [ghVersionGetRelease](ghVersionGetRelease), [ghVersionGetProfileBuild](ghVersionGetProfileBuild), [ghVersionGetBuild](ghVersionGetBuild), [ghVersionGetTitle](ghVersionGetTitle), [ghVersionGetAuthor](ghVersionGetAuthor), [ghVersionGetCopyright](ghVersionGetCopyright), [ghVersionGetPlatform](ghVersionGetPlatform)