VirtualDub Plugin SDK 1.2

accelRunProc video filter method

accelRunProc
------------

Processes a video frame using 3D hardware acceleration.

void accelRunProc(const VDXFilterActivation \*fa, const
VDXFilterFunctions \*ff);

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

Exceptions may be thrown from this function (see
[Except()](ref_vfcallback_Except)).

API version requirement
-----------------------

Requires V15 or later.

Remarks
-------

This is similar to [runProc](ref_vfmethod_runProc) except for 3D
acceleration. Either `runProc` or `accelRunProc` is called exclusively;
the two are never mixed on a filter instance during a run.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
