# libGH

_providing lowlevel procedural abstractions for consistent implementation of multiplatform windowed user interfaces._

Introducing the newest libGH, completely reworked laterally and forward implemented int the heaviest hitting development systems using the most up-to-date and hardest hitting tools available.

Why?

For the `cred`.


So there are two flavours of development available with libGH...

* C-style, using the lowlevel procedural interfaces.

* C++ style, using a whole new slew of hierarchical objects architected especially for RAD.


## C Style Strats

### Getting Started

Getting started with C Style libGH strats assumes you know your way around your own dev system a bit insofar as you know how to create a new project setup.

In your entry point function, main, try the following:

```c
ghWINDOW* pWMain;
ghInit();

pWMain = ghWindowShow( ghWindowInit( ghWindowCreate() ) );

return ghRun();
```


### C Type Reference

* [ghBOOL](ghBOOL)
* [ghERROR](ghERROR)
* [ghFONT](ghFONT)
* [ghGENERIC](ghGENERIC)
* [ghHANDLER](ghHANDLER)
* [ghIMAGE](ghIMAGE)
* [ghMONITOR](ghMONITOR)
* [ghRECT](ghRECT)
* [ghWINDOW](ghWINDOW)


### C Function Reference


* [ghInit](ghInit)

* [ghCreate](ghCreate)
* [ghDBGprintf](ghDBGprintf) :: aka ghDpf
* [ghDBGVRBprintf](ghDBGVRBprintf) :: aka ghDVpf
* [ghDestroy](ghDestroy)
* [ghRectCreate](ghRectCreate)
* [ghRectDestroy](ghRectDestroy)
* [ghRectDup](ghRectDup)
* [ghRectGetExtent2i](ghRectGetExtent2i)
* [ghRectGetHeight](ghRectGetHeight)
* [ghRectGetPosition2i](ghRectGetPosition2i)
* [ghRectGetWidth](ghRectGetWidth)
* [ghRectGetX](ghRectGetX)
* [ghRectGetX2](ghRectGetX2)
* [ghRectGetY](ghRectGetY)
* [ghRectGetY2](ghRectGetY2)
* [ghRectSetExtent2i](ghRectSetExtent2i)
* [ghRectSetExtentPosition2i](ghRectSetExtentPosition2i)
* [ghRectSetHeight](ghRectSetHeight)
* [ghRectSetPosition2i](ghRectSetPosition2i)
* [ghRectSetRect](ghRectSetRect)
* [ghRectSetWidth](ghRectSetWidth)
* [ghRectSetX](ghRectSetX)
* [ghRectSetX2](ghRectSetX2)
* [ghRectSetY](ghRectSetY)
* [ghRectSetY2](ghRectSetY2)
* [ghRunnableCreate](ghRunnableCreate)
* [ghRunnableCreateDefault](ghRunnableCreateDefault)
* [ghRunnableDestroy](ghRunnableDestroy)
* [ghRunnableInit](ghRunnableInit)
* [ghRunnableInitDefault](ghRunnableInitDefault) : tentative
* [ghRunnableShutdown](ghRunnableShutdown)
* [ghTerminalGetCSI](ghTerminalGetCSI)
* [ghTGALoadFromFile](ghTGALoadFromFile) : tentative
* [ghTGASaveToFile](ghTGASaveToFile) : tentative
* [ghVersionGetArchitecture](ghVersionGetArchitecture)
* [ghVersionGetAuthor](ghVersionGetAuthor)
* [ghVersionGetBuild](ghVersionGetBuild)
* [ghVersionGetCopyright](ghVersionGetCopyright)
* [ghVersionGetMajor](ghVersionGetMajor)
* [ghVersionGetMinor](ghVersionGetMinor)
* [ghVersionGetPlatform](ghVersionGetPlatform)
* [ghVersionGetProfileBuild](ghVersionGetProfileBuild)
* [ghVersionGetRelease](ghVersionGetRelease)
* [ghVersionGetRevision](ghVersionGetRevision)
* [ghVersionGetTitle](ghVersionGetTitle)
* [ghWindowCreate](ghWindowCreate)
* [ghWindowDestroy](ghWindowDestroy)
* [ghWindowGetShowState](ghWindowGetShowState)
* [ghWindowGetZIndex](ghWindowGetZIndex)
* [ghWindowInit](ghWindowInit)
* [ghWindowSetParent](ghWindowSetParent)
* [ghWindowSetShowState](ghWindowSetShowState)
* [ghWindowSetZIndex](ghWindowSetZIndex)
* [ghWindowShutdown](ghWindowShutdown)


## C++ Style Strats

### C++ Scalar Type Reference

### C++ Object Type Reference