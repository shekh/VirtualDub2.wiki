VirtualDub Plugin SDK 1.2

getCPUFlags video filter callback

getCPUFlags
-----------

Queries the host for enabled CPU-specific optimizations.

long \_\_cdecl getCPUFlags();

Thread safety
-------------

This method is not thread-safe.

Exceptions
----------

This function must not throw exceptions (see
[Except()](ref_vfcallback_Except)).

Return value
------------

A bitfield indicating which CPU extensions are active:

<table>
<tbody>
<tr class="odd">
<td>CPUF_SUPPORTS_CPUID</td>
<td>The CPU supports the CPUID instruction.</td>
</tr>
<tr class="even">
<td>CPUF_SUPPORTS_FPU</td>
<td>Optimizations using the x87 floating-point unit (FPU) are enabled.</td>
</tr>
<tr class="odd">
<td>CPUF_SUPPORTS_MMX</td>
<td>MMX is enabled.</td>
</tr>
<tr class="even">
<td>CPUF_SUPPORTS_ISSE</td>
<td>The integer portion of Streaming SIMD Extensions (SSE) is enabled. This is the portion of SSE also supported by the original Athlon, including shufw, pinsrw, pextrw, pavgb, pavgw, pmulhuw, movntq, maskmovq, prefetcht0, prefetcht1, prefetcht2, prefetchnta, and sfence.</td>
</tr>
<tr class="odd">
<td>CPUF_SUPPORTS_SSE</td>
<td>Streaming SIMD Extensions (SSE) is available, including floating-point vector instructions.</td>
</tr>
<tr class="even">
<td>CPUF_SUPPORTS_SSE2</td>
<td>Streaming SIMD Extensions 2 (SSE2) is available, including 128-bit integer vector instructions.</td>
</tr>
<tr class="odd">
<td>CPUF_SUPPORTS_3DNOW</td>
<td>3DNow! is available, including 64-bit floating-point instructions.</td>
</tr>
<tr class="even">
<td>CPUF_SUPPORTS_3DNOW_EXT</td>
<td>3DNow! Professional is available.</td>
</tr>
</tbody>
</table>

Remarks
-------

This function returns the set of currently *enabled* CPU extensions,
which is not always the same as the available extensions. Usually these
will be the same, but it is possible for the user to override the
enabled CPU extensions.

The enabled set can change between calls. If this is a problem, the
value should be cached appropriately.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
