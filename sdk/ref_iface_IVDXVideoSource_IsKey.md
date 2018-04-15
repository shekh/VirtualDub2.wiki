VirtualDub Plugin SDK 1.2

IVDXVideoSource interface

IVDXVideoSource:: IsKey
-----------------------

Returns true if the sample corresponds to a key frame, false otherwise.

bool IsKey(sint64 sample\_num);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>sample_num</td>
<td>Number of sample being queried.</td>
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

The result of IsKey() should be consistent between calls for the same
sample, and with the information returned by GetSampleInfo().

For a video source that follows the traditional AVI predictive model,
this function returns true for a key frame and false for a delta frame
or null frame. The first frame in the source should always be a key
frame.

Video sources that use bidirectional prediction, such as MPEG-1/2,
should return true for an I frame and false for P and B frames.

When using the default I/P decoder model, IsKey() is called frequently.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
