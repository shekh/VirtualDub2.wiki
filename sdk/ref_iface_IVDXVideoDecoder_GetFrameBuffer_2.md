VirtualDub Plugin SDK 1.2

IVDXVideoDecoder interface

IVDXVideoDecoder:: GetFrameBuffer
---------------------------------

Returns a pointer to the raw frame buffer.

const void \*GetFrameBuffer();

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Return value
------------

A pointer to the base of the frame buffer.

Remarks
-------

The returned pointer may be different from the `data` pointer returned
by GetTargetFormat() if the image is stored in bottom-up orientation.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
