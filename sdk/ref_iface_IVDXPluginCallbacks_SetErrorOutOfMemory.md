VirtualDub Plugin SDK 1.2

IVDXPluginCallbacks interface

IVDXPluginCallbacks:: SetErrorOutOfMemory
-----------------------------------------

Sets the current error to an out-of-memory error.

void SetErrorOutOfMemory();

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>format</td>
<td>printf-style format to apply to subsequent arguments to produce the error string.</td>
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

Remarks
-------

This allows an out-of-memory error to be returned from certain methods
that are able to return errors; not calling any of the set-error methods
implies normal return value semantics. It cannot be called from some
methods that are defined not to fail.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
