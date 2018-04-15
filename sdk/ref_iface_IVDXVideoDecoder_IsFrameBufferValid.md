VirtualDub Plugin SDK 1.2

IVDXVideoDecoder interface

IVDXVideoDecoder:: IsFrameBufferValid
-------------------------------------

True if the frame buffer in the decoder holds a valid decoded frame.

bool IsFrameBufferValid();

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
