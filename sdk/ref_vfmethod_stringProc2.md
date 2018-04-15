VirtualDub Plugin SDK 1.2

stringProc2 video filter method

stringProc2
-----------

Creates a user-readable string description of the filter instance's
current configuration.

void stringProc2(const VDXFilterActivation \*fa, const
VDXFilterFunctions \*ff, char \*buf, int maxlen);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>fa</td>
<td>Pointer to filter activation structure.</td>
</tr>
<tr class="even">
<td>ff</td>
<td>Pointer to callback function structure.</td>
</tr>
<tr class="odd">
<td>buf</td>
<td>Buffer to receive string.</td>
</tr>
<tr class="even">
<td>maxlen</td>
<td>Size of the buffer, in bytes. This includes the terminating null.</td>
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

Default behavior
----------------

If omitted, no default action is taken.

Remarks
-------

This function is the same as [stringProc](ref_vfmethod_stringProc),
except that this version supplies the length of the buffer, to avoid
buffer overflows. New filters should supply both this function and
stringProc; 1.4.10 and earlier will use the the older function, and
1.4.11 will use this version.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
