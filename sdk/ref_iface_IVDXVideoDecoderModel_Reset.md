VirtualDub Plugin SDK 1.2

IVDXVideoDecoderModel interface

IVDXVideoDecoderModel:: Reset
-----------------------------

Resets the decoder model back to an empty decoder state.

void Reset();

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Remarks
-------

Reset() empties any cached frame data from the modeled decoder, so any
subsequent frame decode sequences start from scratch.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
