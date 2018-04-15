VirtualDub Plugin SDK 1.2

IVDXAudioSource interface

IVDXAudioSource:: GetAudioSourceInfo
------------------------------------

Queries the audio source for basic source information.

void GetAudioSourceInfo(VDXAudioSourceInfo& info);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>info</td>
<td>[out] Basic information about this audio source.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
