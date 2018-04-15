VirtualDub Plugin SDK 1.2

IVDXInputFile interface

IVDXInputFile:: Init
--------------------

Opens a file with the given options.

void Init(const wchar\_t \*path, IVDXInputOptions \*options);

Parameters
----------

<table>
<tbody>
<tr class="odd">
<td>path</td>
<td>Path of file to be opened.</td>
</tr>
<tr class="even">
<td>options</td>
<td>Options object with settings to customize the file open. This may be NULL.</td>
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

Remarks
-------

This method can only be called once per input file object; to open
another file, another input object must be created.

Although usually hosts will detect non-existent file paths beforehand,
this method must still handle file-not-found, access denied, and other
errors that may occur during the file open.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
