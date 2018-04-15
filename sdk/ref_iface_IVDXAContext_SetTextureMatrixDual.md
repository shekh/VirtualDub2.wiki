VirtualDub Plugin SDK 1.2

IVDXAContext interface

IVDXAContext:: SetTextureMatrixDual
-----------------------------------

Sets a 4x3 matrix to use for generating two pairs of texture sampling
coordinates.

void SetTextureMatrixDual(uint32 coordIndex, uint32 textureHandle, float
xoffset1, float yoffset1, float xoffset2, float yoffset2);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>coordIndex</td>
<td>Texture coordinate set to apply a matrix to (0-7).</td>
</tr>
<tr class="even">
<td>textureHandle</td>
<td>Handle of texture to use as a basis for computing texture coordinates.</td>
</tr>
<tr class="odd">
<td>xoffset1</td>
<td>Horizontal texel position of top-left coordinate of texture rectangle to sample for the first two texture coordinates.</td>
</tr>
<tr class="even">
<td>yoffset1</td>
<td>Vertical texel position of top-left coordinate of texture rectangle to sample for the first two texture coordinate.</td>
</tr>
<tr class="odd">
<td>xoffset2</td>
<td>Horizontal texel position of top-left coordinate of texture rectangle to sample for the second two texture coordinates.</td>
</tr>
<tr class="even">
<td>yoffset2</td>
<td>Vertical texel position of top-left coordinate of texture rectangle to sample for the second two texture coordinate.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Remarks
-------

This method is used to pack two sets of texture coordinates into one
texture coordinate slot by using all four components of the texture
coordinate interpolator. The first pair of texture coordinates is placed
in the `x` and `y` components, while the second pair of texture
coordinates is placed in the `w` and `z` components. Note that the
second pair is in reversed order (`wz` instead of `zw`) in order to take
advantage of the `.wzyx` swizzle in pixel shader model 2.0.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
