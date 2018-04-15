VirtualDub Plugin SDK 1.2

IVDXAContext interface

IVDXAContext:: FillRects
------------------------

Fills rectangular regions of a render target with a solid color.

void FillRects(uint32 renderTargetHandle, uint32 rectCount, const
VDXRect \*rects, uint32 colorARGB);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>renderTargetHandle</td>
<td>Handle of render target on which to draw; must be valid (non-zero).</td>
</tr>
<tr class="even">
<td>rectCount</td>
<td>Number of rectangles.</td>
</tr>
<tr class="odd">
<td>rects</td>
<td>Pointer to array of rectangles to fill.</td>
</tr>
<tr class="even">
<td>colorARGB</td>
<td>Fill color to use, represented as a 32-bit ARGB color in the form 0xAARRGGBB. This format is independent of the format of the render target.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Remarks
-------

Empty rectangles are silently discarded and rectangles outside of the
render target bounds are clipped.

As a special case, if rects is NULL and rectCount &gt; 0, the entire
render target is filled. This avoids the need to manually query the
render target dimensions.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
