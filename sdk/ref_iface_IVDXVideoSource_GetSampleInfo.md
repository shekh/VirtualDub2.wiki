VirtualDub Plugin SDK 1.2

IVDXVideoSource interface

IVDXVideoSource:: GetSampleInfo
-------------------------------

Retrieves information about a specific sample.

void GetSampleInfo(sint64 sample\_num, VDXVideoFrameInfo& frameInfo);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>sample_num</td>
<td>Number of sample for which information is being queried.</td>
</tr>
<tr class="even">
<td>frameInfo</td>
<td>Object in which to place information about the sample.</td>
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

The information for a sample must be consistent; it may not change
between calls to GetSampleInfo() for the same sample on the same video
source instance.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
