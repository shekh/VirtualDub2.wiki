VirtualDub Plugin SDK 1.2

IVDXStreamSource interface

IVDXStreamSource:: SetDecodeErrorMode
-------------------------------------

Sets the error handling strategy for the stream source.

void SetDecodeErrorMode(ErrorMode mode);

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Remarks
-------

The requested error mode must be one for which
[IsDecodeErrorModeSupported()](ref_iface_IVDXStreamSource_IsDecodeErrorModeSupported)
returns `true`.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
