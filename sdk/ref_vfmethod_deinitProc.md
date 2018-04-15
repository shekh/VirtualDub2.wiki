VirtualDub Plugin SDK 1.2

deinitProc video filter method

deinitProc
----------

Cleans up per-instance data for a filter.

void deinitProc(VDXFilterActivation \*fa, const VDXFilterFunctions
\*ff);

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

This function is called whenever a filter instance is about to be
destroyed, and gives the filter a chance to dispose of persistent filter
data. Simple filters will not need this function.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
