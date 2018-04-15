VirtualDub Plugin SDK 1.2

VDXPixmapFormat enumeration

<span id="ID0EFA">Description</span>
------------------------------------

The `VDXPixmapFormat` enumeration is used to indicate bitfield and color
space encoding for pixels.

<span id="ID0EDA">Values</span>
-------------------------------

<table>
<tbody>
<tr class="odd">
<td>Null</td>
<td>Invalid, unspecified, or default format.</td>
</tr>
<tr class="even">
<td>XRGB1555</td>
<td>16-bit RGB, 5 bits per sample, RGB bitfield ordering</td>
</tr>
<tr class="odd">
<td>RGB565</td>
<td>16-bit RGB, 5 bits per red/blue sample, 6 bits per green sample, RGB bitfield ordering</td>
</tr>
<tr class="even">
<td>RGB888</td>
<td>24-bit RGB, 8 bits per sample, BGR byte ordering</td>
</tr>
<tr class="odd">
<td>XRGB8888</td>
<td>32-bit RGB, 8 bits per sample, BGR byte ordering followed by unused byte</td>
</tr>
<tr class="even">
<td>Y8</td>
<td>Luma-only (grayscale) encoding, with luma range according to BT.601</td>
</tr>
<tr class="odd">
<td>YUV422_UYVY</td>
<td>4:2:2 YCbCr interleaved encoding (half horizontal chroma resolution), Cb/Y1/Cr/Y2 byte order</td>
</tr>
<tr class="even">
<td>YUV422_YUYV</td>
<td>4:2:2 YCbCr interleaved encoding (half horizontal chroma resolution), Y1/Cb/Y2/Cr byte order</td>
</tr>
<tr class="odd">
<td>YUV444_Planar</td>
<td>4:4:4 YCbCr planar encoding (full chroma resolution)</td>
</tr>
<tr class="even">
<td>YUV422_Planar</td>
<td>4:2:2 YCbCr planar encoding (half horizontal chroma resolution); chroma samples are coaligned with left luma sample</td>
</tr>
<tr class="odd">
<td>YUV420_Planar</td>
<td>4:2:0 YCbCr planar encoding (half horizontal/vertical chroma resolution); chroma samples are midway between left luma samples</td>
</tr>
<tr class="even">
<td>YUV411_Planar</td>
<td>4:1:1 YCbCr planar encoding (quarter horizontal chroma resolution); chroma samples are coaligned with leftmost luma sample</td>
</tr>
<tr class="odd">
<td>YUV410_Planar</td>
<td>4:1:0 YCbCr planar encoding (quarter horizontal/vertical chroma resolution)</td>
</tr>
<tr class="even">
<td>YUV420i_Planar</td>
<td>4:2:0 YCbCr interlaced planar encoding (quarter horizontal/vertical chroma resolution). Chroma samples are coaligned with the left luma sample in each 2x2 block and centered vertically. However, for each plane, the even scanlines correspond to one field while the odd scanlines correspond to another. This means that the vertical relationship between chroma samples is different between even and odd fields.</td>
</tr>
<tr class="odd">
<td>YUV420it_Planar</td>
<td>Same as the even (top) scanlines of the <code>YUV420i_Planar</code> format. In this format, the chroma samples are coaligned with the left luma samples of each 2x2 block, but positioned one-quarter of the way down from the top samples to the bottom ones.</td>
</tr>
<tr class="even">
<td>YUV420ib_Planar</td>
<td>Same as the odd (bottom) scanlines of the <code>YUV420i_Planar</code> format. In this format, the chroma samples are coaligned with the left luma samples of each 2x2 block, but positioned three-quarters of the way down from the top samples to the bottom ones.</td>
</tr>
<tr class="odd">
<td>*_FR</td>
<td>Same as the base format, but using full range encoding (0-255 for luma and chroma).</td>
</tr>
<tr class="even">
<td>*_709</td>
<td>Same as the base format, but using the Rec. 709 color space instead of Rec. 601.</td>
</tr>
<tr class="odd">
<td>VDXA_RGB</td>
<td><strong>Video filters only</strong>: 3D accelerated RGB image format.</td>
</tr>
<tr class="even">
<td>VDXA_YUV</td>
<td><strong>Video filters only</strong>: 3D accelerated YCbCr image format (Rec. 601 / limited-range).</td>
</tr>
</tbody>
</table>

<span id="ID0EBA">Remarks</span>
--------------------------------

All undecorated YCbCr encodings use the Rec. 601 color space, with
luminance having a range of 16-235 for black to white and chrominance
using 16-240. Formats with the `_709` tag use the Rec. 709 color space
instead, which is usually used for high-definition (HD) video. `_FR` tag
are full-range and use the full 0-255 range for both luma and chroma.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
