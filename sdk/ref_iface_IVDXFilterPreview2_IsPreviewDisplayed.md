VirtualDub Plugin SDK 1.2

IVDXFilterPreview2 interface

IVDXFilterPreview2:: IsPreviewDisplayed
---------------------------------------

Queries whether the preview window is disabled.

bool IsPreviewDisplayed();

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Return value
------------

Returns true if the preview window is displayed, and false otherwise.

API version requirement
-----------------------

Requires V11 or later.

Remarks
-------

If preview is not enabled, IsPreviewDisplayed() returns false.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
