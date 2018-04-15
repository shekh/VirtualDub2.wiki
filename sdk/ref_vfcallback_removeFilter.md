VirtualDub Plugin SDK 1.2

removeFilter video filter callback

removeFilter
------------

Remove a filter from the global filter list.

void \_\_cdecl removeFilter(FilterDefinition \*fd);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>fd</td>
<td>Runtime FilterDefinition structure for the filter being removed. This <strong>must</strong> be the pointer returned from <a href="ref_vfcallback_addFilter">addFilter()</a>, not the original FilterDefinition structure used to register the filter.</td>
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

Remarks
-------

This function was intended to be used to remove a DLL's filters from the
global list when the DLL is unloaded. However, older versions of
VirtualDub do not unload filter DLLs, and newer versions do dynamic
unloading and automatically remove associated filters when a module is
unloaded. As such, it is not necessary to call this function.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
