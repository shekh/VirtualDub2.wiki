VirtualDub Plugin SDK 1.2

IVDXFilterPreview interface

IVDXFilterPreview:: SetButtonCallback
-------------------------------------

Sets the callback issued when the preview window is opened or closed.

void SetButtonCallback(VDXFilterPreviewButtonCallback cb, void
\*cbdata);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>cb</td>
<td>Callback function to call when preview window open state changes.</td>
</tr>
<tr class="even">
<td>cbdata</td>
<td>Abstract data to be passed to callback function.</td>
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
