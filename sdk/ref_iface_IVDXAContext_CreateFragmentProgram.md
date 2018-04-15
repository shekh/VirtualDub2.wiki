VirtualDub Plugin SDK 1.2

IVDXAContext interface

IVDXAContext:: CreateFragmentProgram
------------------------------------

Creates a fragment program from a byte code description.

uint32 CreateFragmentProgram(VDXAProgramFormat programFormat, const void
\*data, uint32 length);

Parameters
----------

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td>programFormat</td>
<td>Byte code format type.
<dl>
<dt>kVDXAPF_D3D9ByteCodePS20</dt>
<dd>Direct3D 9 pixel shader targeting the <code>ps_2_0</code> profile.
</dd>
</dl></td>
</tr>
<tr class="even">
<td>data</td>
<td>Pointer to byte code data.</td>
</tr>
<tr class="odd">
<td>length</td>
<td>Length of byte code data, in bytes.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Return value
------------

Handle to created fragment program, or zero on failure.

Remarks
-------

This method is expensive and should be called in `startProc`, not in
`accelRunProc`.

Currently, the supplied byte code program must target the Direct3D 9
shader model 2.0 profile. This is for hardware compatibility and
emulation reasons. The runtime will fail the creation if a shader is
compiled against the `ps_2_x` or `ps_3_0` profile.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
