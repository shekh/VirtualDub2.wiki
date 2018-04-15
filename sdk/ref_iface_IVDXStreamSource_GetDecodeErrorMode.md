VirtualDub Plugin SDK 1.2

IVDXStreamSource interface

IVDXStreamSource:: GetDecodeErrorMode
-------------------------------------

Queries the stream source for the current error handling strategy.

ErrorMode GetDecodeErrorMode();

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Return value
------------

The current error handling mode for this stream source.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
