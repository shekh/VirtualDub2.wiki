VirtualDub Plugin SDK 1.2

IVDXInputOptions interface

IVDXInputOptions:: Write
------------------------

Writes the contents of the option structure to a block of memory.

uint32 Write(void \*buf, uint32 buflen);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>buf</td>
<td>Buffer to accept serialized data. This can be NULL to determine the size of the required buffer.</td>
</tr>
<tr class="even">
<td>buflen</td>
<td>Length of buffer pointed to by buf, in bytes. This must be zero if buf == NULL.</td>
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

If the size of the buffer is at least enough to hold the serialized
data, the number of bytes written to buf is returned. Otherwise, the
number of bytes required is returned.

Remarks
-------

This function is typically called twice: once to retrieve the required
buffer size, and again to actually write the data. The size of the data
should always be consistent between calls.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
