VirtualDub Plugin SDK 1.2

IVDXAContext interface

IVDXAContext:: CreateTexture2D
------------------------------

Creates a 2D texture.

uint32 CreateTexture2D(uint32 width, uint32 height, uint32 mipCount,
VDXAFormat format, bool wrap, const VDXAInitData2D \*initData);

Parameters
----------

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td>width</td>
<td>Width of texture, in pixels.</td>
</tr>
<tr class="even">
<td>height</td>
<td>Height of texture, in pixels.</td>
</tr>
<tr class="odd">
<td>mipCount</td>
<td>Number of mipmaps in the texture.</td>
</tr>
<tr class="even">
<td>format</td>
<td>Format of texels in the texture.
<dl>
<dt>kVDXAF_A8R8G8B8</dt>
<dd>32-bit RGB texture with 8-bit components, ordered B/G/R/A in memory.
</dd>
</dl></td>
</tr>
<tr class="odd">
<td>wrap</td>
<td>True if the texture should be interpreted as repeating out to infinity beyond its borders (wrap addressing); false if the borders should be extended (clamp addressing).</td>
</tr>
<tr class="even">
<td>initData</td>
<td>Pointer to array of initialization data structures to initialize the texture. One element is required per mipmap. The first structure corresponds to the largest mipmap and each successive structure points to an image that is half the width and height, rounding down.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Return value
------------

A handle for the texture, or zero on failure.

Remarks
-------

This method is expensive and should be called in `startProc`, not in
`accelRunProc`.

The allocated texture may be larger than requested to satisfy hardware
restrictions. When this occurs, the texture image is extended to fill
the remaining area to satisfy clamp semantics. For this reason, wrapping
should be requested only when the texture dimensions are powers of two.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
