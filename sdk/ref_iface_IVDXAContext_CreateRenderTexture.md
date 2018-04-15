VirtualDub Plugin SDK 1.2

IVDXAContext interface

IVDXAContext:: CreateRenderTexture
----------------------------------

Creates a renderable texture for off-screen rendering.

uint32 CreateRenderTexture(uint32 width, uint32 height, uint32
borderWidth, uint32 borderHeight, VDXAFormat format, bool wrap);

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
<td>borderWidth</td>
<td>Maximum number of pixels of border required horizontally.</td>
</tr>
<tr class="even">
<td>borderHeight</td>
<td>Maximum number of pixels of border required vertically.</td>
</tr>
<tr class="odd">
<td>format</td>
<td>Pixel format to use for off-screen buffer.
<dl>
<dt>kVDXAF_A8R8G8B8</dt>
<dd>32-bit RGB texture with 8-bit components, ordered B/G/R/A in memory.
</dd>
</dl></td>
</tr>
<tr class="even">
<td>wrap</td>
<td>True if the texture should use wrap addressing; false if it should use clamping.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Remarks
-------

This method is expensive and should be called in `startProc`, not in
`accelRunProc`.

Wrapping is only available if the requested width and height are powers
of two.

The border width and height are used to control rendering to the buffer
so that any necessary borders are created to support sampling slightly
outside of the texture bounds.

Renderable textures require persistent VRAM allocations and should be
used sparingly. Using too many renderable textures increases VRAM
pressure and can result in slow rendering or even allocation failure.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
