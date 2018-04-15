VirtualDub Plugin SDK 1.2

IVDXInputDriver interface

IVDXInputDriver:: CreateInputFile
---------------------------------

Creates an input file of the type managed by the input driver.

bool CreateInputFile(uint32 flags, IVDXInputFile \*\*ppFile);

Parameters
----------

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr class="odd">
<td>flags</td>
<td>Flags to customize the input file object behavior.
<dl>
<dt>kFlagQuiet (0x00000001)</dt>
<dd>Indicates that this object is being used as part of an automated process and dialogs should be avoided if possible.
</dd>
</dl></td>
</tr>
<tr class="even">
<td>ppFile</td>
<td>Pointer to variable to receive new input file object.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Return value
------------

True if an input file object was created, or false if out of memory.

Remarks
-------

The input file object should have an outstanding reference on it.
VirtualDub will call `IVDXUnknown::Release()` for this reference when it
is finished with the object.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
