VirtualDub Plugin SDK 1.2

IVDXInputFile interface

IVDXInputFile:: PromptForOptions
--------------------------------

Displays a dialog asking the user to set options for interpreting a file
and creates an object with the options.

bool PromptForOptions(VDXHWND hwnd, IVDXInputOptions \*\*ppOptions);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>hwnd</td>
<td>Parent window handle to use for the interactive dialog.</td>
</tr>
<tr class="even">
<td>ppOptions</td>
<td>Pointer to variable to receive options object.</td>
</tr>
</tbody>
</table>

Thread safety
-------------

This method is not thread-safe.

Errors
------

Errors may not be returned from this function (see
[SetError()](ref_iface_IVDXPluginCallbacks_SetError)).

Return value
------------

True if successful, false if out of memory or the user cancels.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
