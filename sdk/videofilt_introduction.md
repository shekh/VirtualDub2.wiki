VirtualDub Plugin SDK 1.2

About video filters

Video filter plugins allow custom image processing algorithms to be
integrated into VirtualDub's video processing pipeline.

### <span id="ID0EHA">Processing model</span>

The video filter pipeline consists of a linear chain of filter
instances, where a video frame enters in the start of the chain and
emerges out the back:

<table>
<tbody>
<tr class="odd">
<td>start</td>
<td>deinterlace</td>
<td>resize</td>
<td>blur</td>
<td>output</td>
</tr>
</tbody>
</table>

Each video filter instance receives a source frame and a destination
buffer and is responsible for processing the frame into the destination
buffer. The source and destination sizes can be different, allowing a
video filter to shrink or enlarge video as it passes through.

Filter instances do not interact with each other; all interaction is
through the host, which moves frames between instances as required.

### <span id="ID0EBA">Sequence transformations</span>

Video filters can also add or remove video frames by controlling the
timing of video frames. By default, the output video stream corresponds
1:1 with the input stream, such that frame 547 in the output is a
processed version of frame 547 in the input. A video filter can choose
to change this mapping, however, allowing frames to be reordered,
duplicated, or dropped prior to reaching the filter. It is also possible
to change the length and frame rate of the video stream.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
