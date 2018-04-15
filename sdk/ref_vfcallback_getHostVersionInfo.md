VirtualDub Plugin SDK 1.2

getHostVersionInfo video filter callback

getHostVersionInfo
------------------

Returns information about the identity and version of the host.

long \_\_cdecl getHostVersionInfo(char \*buffer, int len);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>buffer</td>
<td>Pointer to buffer to receive version string.</td>
</tr>
<tr class="even">
<td>len</td>
<td>Maximum number of characters to place in the buffer, including the null terminator.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Exceptions
----------

This function must not throw exceptions (see
[Except()](ref_vfcallback_Except)).

Return value
------------

The build number of the host.

Remarks
-------

This is mainly intended for informative purposes. Decisions regarding
the host capabilities should be made using the API version instead,
whenever possible.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
