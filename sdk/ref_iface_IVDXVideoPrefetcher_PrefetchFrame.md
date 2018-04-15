VirtualDub Plugin SDK 1.2

IVDXVideoPrefetcher interface

IVDXVideoPrefetcher:: PrefetchFrame
-----------------------------------

Requests prefetch for a source frame.

void PrefetchFrame(sint32 srcIndex, sint64 frame, uint64 cookie);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>srcIndex</td>
<td>Source stream index to prefetch from. Must be zero.</td>
</tr>
<tr class="even">
<td>frame</td>
<td>Frame number to prefetch.</td>
</tr>
<tr class="odd">
<td>cookie</td>
<td>Arbitrary 64-bit integer value to associate with the frame prefetch.</td>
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

This is the main method a video filter uses to tell the host which
source frames are needed to produce an output frame. The host waits
until all requested frames are available before invoking the runProc()
function.

The cookie is an arbitrary value for use by the filter which is not
interpreted or modified by the host. It is returned through the
`mCookie` field of the `VDXFBitmap` structure.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
