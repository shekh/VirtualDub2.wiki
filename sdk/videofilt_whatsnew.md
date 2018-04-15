VirtualDub Plugin SDK 1.2

What's new in the video filter API

Periodically new features are added to the VirtualDub filter API. Except
where noted, these features are implemented such that their use is
optional; old filters continue to work in hosts supporting newer
versions, and filters can be made to work with older hosts through
version detection.

### <span id="ID0ERA">API version 16 (VirtualDub 1.10.1)</span>

-   Support for fetching from multiple sources.
-   [Removal of deprecated features (HDC, last frame buffer, defaulting
    to matching stream 0 layout).](videofilt_breakingchanges)

### <span id="ID0EPA">API version 15 (VirtualDub 1.9.3)</span>

-   Support for 3D GPU based acceleration (VDXA).

### <span id="ID0ENA">API version 14 (VirtualDub 1.9.1)</span>

-   All filter frames are now tagged with their frame number and
    starting/ending timestamps.
-   [paramProc](ref_vfmethod_paramProc) can now specify
    `FILTERPARAM_ALIGN_SCANLINES` to request 16-byte alignment for
    source and output buffer scanlines.
-   A filter can indicate when its output depends only on its input and
    configuration parameters, and not frame numbers, by means of the
    `FILTERPARAM_PURE_TRANSFORM` flag.
-   [copyProc2](ref_vfmethod_copyProc2) has been added to fix an
    annoyance with the activation structure pointer.
-   Filters may reference multiple source frames via the
    [prefetchProc2](ref_vfmethod_prefetchProc2) method.
-   Smart rendering is now supported directly on filters, by allowing
    the filter itself to note when a direct copy is possible through a
    direct-mode prefetch.
-   Pixel aspect ratio is now specified on filter buffers when
    available, and filters can alter the PAR as appropriate.
-   A method called [eventProc](ref_vfmethod_eventProc) has been
    added to notify the filter of out of band events, such as upstream
    parameter changes that require cache invalidation.

### <span id="ID0ELA">API version 13 (VirtualDub 1.8.2)</span>

-   `FilterStateInfo` now includes the output frame as well as the
    destination frame.

### <span id="ID0EJA">API version 12 (VirtualDub 1.8.0)</span>

-   Support for processing YCbCr encoded video.
-   Filters can modify the frame timing and length of a video stream.

### <span id="ID0EHA">API version 11 (VirtualDub 1.7.0)</span>

-   The `src` bitmap structure is guaranteed to be set up prior to
    configProc and can be used for UI purposes when video is present.
-   Added `IVDXFilterPreview2` interface to allow filters to determine
    if the preview window is still open or not.

### <span id="ID0EFA">API version 10 (VirtualDub 1.5.10)</span>

-   The `FilterStateInfo` structure now has a flags field indicating
    whether the filter chain is being initialized for preview,
    processing, or real-time (capture) mode.

### <span id="ID0EDA">API version 9 (VirtualDub 1.4.12)</span>

-   Added copyProc to support full C++ object semantics for filter data.

### <span id="ID0EBA">API version 8 (VirtualDub 1.4.11)</span>

-   Added stringProc2 as a bounds-checked version of stringProc.

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
