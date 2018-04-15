VirtualDub Plugin SDK 1.2

IVDXInputFile interface

IVDXInputFile:: Append
----------------------

Appends the streams in the given file to the current streams, forming
larger virtual streams.

bool Append(const wchar\_t \*path);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>path</td>
<td>Path of file to be appended, or NULL to query if appending is supported.</td>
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

If path is non-NULL, return true if append was successful, and false if
append was silently aborted (perhaps due to user intervention); if path
is NULL, returns true if appending was successful.

Remarks
-------

The appending is virtual; it must not alter the source files on disk.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
