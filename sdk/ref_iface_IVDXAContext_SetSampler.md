VirtualDub Plugin SDK 1.2

IVDXAContext interface

IVDXAContext:: SetSampler
-------------------------

Binds a texture to a texture sampler.

void SetSampler(uint32 samplerIndex, uint32 textureHandle,
VDXAFilterMode filterMode);

Parameters
----------

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td>samplerIndex</td>
<td>Index of sampler to bind (0-15).</td>
</tr>
<tr class="even">
<td>textureHandle</td>
<td>Texture handle to bind to the sampler. Use zero to unbind a texture.</td>
</tr>
<tr class="odd">
<td>filterMode</td>
<td>Filtering mode to use when sampling the texture.
<dl>
<dt>kVDXAFilt_Point</dt>
<dd>Point sample in X/Y directions; disable mipmapping.
</dd>
<dt>kVDXAFilt_Bilinear</dt>
<dd>Use bilinear filtering in X/Y directions; disable mipmapping.
</dd>
<dt>kVDXAFilt_BilinearMip</dt>
<dd>Use bilinear filtering in X/Y directions; select nearest mip-map.
</dd>
</dl></td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Remarks
-------

This method is used to select which textures are accessible to the
fragment program.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
