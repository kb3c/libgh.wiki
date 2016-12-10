`void ghRectDestroy( ghRECT* pr )`

Destroy (free) previously allocated `ghRECT`.

**NOTE:** this is a specialized convenience function for the generic `ghDestroy`. Calling `ghDestroy` on a `ghRECT` will indirectly call this function.

**See Also:**

[ghRectCreate](ghRectCreate), [ghRectGetExtent2i](ghRectGetExtent2i), [ghRectSetExtent2i](ghRectSetExtent2i)

[ghDestroy](ghDestroy)