VirtualDub Plugin SDK 1.2

IVDXStreamSource interface

IVDXStreamSource:: GetStreamSourceInfo
--------------------------------------

Obtains basic information about the stream.

void GetStreamSourceInfo(VDXStreamSourceInfo& info);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>info</td>
<td>Object to fill out with stream information.</td>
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

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
