VirtualDub Plugin SDK 1.2

ExceptOutOfMemory video filter callback

ExceptOutOfMemory
-----------------

Throws an out-of-memory exception.

void \_\_cdecl ExceptOutOfMemory();

Thread safety
-------------

This method is not thread-safe.

Exceptions
----------

This function must not throw exceptions (see
[Except()](ref_vfcallback_Except)).

Remarks
-------

This may only be called in callback functions that expect exceptions.
This function does not return.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
