VirtualDub Plugin SDK 1.2

Direct mode

*Direct mode* allows a host to retrieve the raw data and format of a
stream and copy it into another stream without requiring decoding or
recompression. While greatly restrictive in terms of processing, this is
advantageous from performance and quality preservation standpoints when
possible.

### <span id="ID0EBA">Exposing stream data directly</span>

To support direct mode, a source must support the
[GetDirectFormat()](ref_iface_IVDXStreamSource_GetDirectFormat) and
[GetDirectFormatLen()](ref_iface_IVDXStreamSource_GetDirectFormatLen)
methods. These expose the stream formats as either a Windows
`BITMAPINFOHEADER` for video stream sources, or `WAVEFORMATEX` for audio
stream sources. If `NULL` is returned, then direct mode is not possible
for the given stream.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
