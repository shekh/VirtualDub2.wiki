VirtualDub Plugin SDK 1.2

IVDXFilterPreview interface

IVDXFilterPreview:: isPreviewEnabled
------------------------------------

Queries whether previewing is enabled.

bool isPreviewEnabled();

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Return value
------------

Returns true if a video source is available and previewing is enabled,
false otherwise.

Remarks
-------

Note that this function queries whether preview is possible, not whether
the preview window is currently displayed.

Filters can be configured when no video source is present. In that case,
no live preview is possible.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
