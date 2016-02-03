`ghRET ghWindowSetParent( ghWINDOW* pwnd, ghWINDOW* pparent )`

**Description**

Set the parent of the specified valid ghWINDOW to pparent.

NOTE: Setting the parent of a window to NULL *should* reparent to the root window (or Desktop).

**See Also:**

[ghWindowGetParent](ghWindowGetParent)