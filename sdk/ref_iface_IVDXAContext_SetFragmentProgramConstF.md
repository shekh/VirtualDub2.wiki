VirtualDub Plugin SDK 1.2

IVDXAContext interface

IVDXAContext:: SetFragmentProgramConstF
---------------------------------------

Sets parameter constants for fragment program execution.

void SetFragmentProgramConstF(uint32 startIndex, uint32 count, const
float \*values);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>startIndex</td>
<td>Starting index of constants to load.</td>
</tr>
<tr class="even">
<td>count</td>
<td>Number of constants to load; must be greater than zero.</td>
</tr>
<tr class="odd">
<td>values</td>
<td>Pointer to 4*count float values to load as constant data.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Remarks
-------

All floating-point values must be valid. An error is thrown if an
infinity or Not-a-Number (NaN) value is detected in the data.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
