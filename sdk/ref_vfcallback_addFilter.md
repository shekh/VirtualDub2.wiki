VirtualDub Plugin SDK 1.2

addFilter video filter callback

addFilter
---------

Add a filter to the global filter list.

FilterDefinition \*\_\_cdecl addFilter(VDXFilterModule \*fm,
FilterDefinition \*fd, int fd\_len);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>fm</td>
<td>VDXFilterModule with which the filter is associated.</td>
</tr>
<tr class="even">
<td>fd</td>
<td>FilterDefinition structure describing the filter.</td>
</tr>
<tr class="odd">
<td>fd_len</td>
<td>Size of the FilterDefinition structure, in bytes.</td>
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

Pointer to runtime FilterDefinition structure.

Remarks
-------

This function is used in the DLL initialization process to register all
of the filters contained in the DLL.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
