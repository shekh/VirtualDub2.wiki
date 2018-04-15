VirtualDub Plugin SDK 1.2

Introduction

This SDK describes how to make plugins for VirtualDub 1.4.12 or higher.
Features implemented through VirtualDub 1.10.1 are covered.

------------------------------------------------------------------------

[What's new](whatsnew)

## General

[Setting up your development environment](general_devenv)  
[Conventions](general_conventions)  
[Plugin initialization](general_init)  
[Dynamic loading](general_dynamicloading)  
[Reference counting](general_refcounting) 
[Using CPU extensions](general_cpuextensions.md)  

## Video filters

[Introduction](videofilt_introduction)  
[What's new](videofilt_whatsnew)  
[Breaking changes](videofilt_breakingchanges)  
[Gotchas](videofilt_gotchas)  
[Deprecated features](videofilt_deprecatedfeatures)  
[Migrating from the old Filter SDK](videofilt_migratingfromfiltersdk)  

### Writing a video filter

[Programming model](videofilt_programmingmodel)  
[Handling bitmaps](videofilt_handlingbitmaps)  
[Creating a video filter](videofilt_creatingavideofilter)  
[Setting filter parameters](videofilt_settingfilterparameters)  
[Processing video frames](videofilt_processingvideoframes)  
[Managing filter data](videofilt_managingfilterdata)  
[Creating time-varying filters](videofilt_creatingtimevaryingfilters)  
[Handling aspect ratio](videofilt_aspectratio)  
[Prefetching multiple source frames](videofilt_prefetchingmultiplesourceframes)  
[Handling multiple sources](videofilt_handlingmultiplesources)  
[Making a filter configurable](videofilt_makingafilterconfigurable)  
[Scripting support](videofilt_scriptingsupport)  
[CPU dependent optimization](videofilt_cpudependentoptimization)  
*VDXA index omitted*  

### VDXFrame

[Getting started](videofilt_vdxframe_gettingstarted)  
[Writing the module entry point](videofilt_vdxframe_writingthemoduleentrypoint)  
[Creating a video filter](videofilt_vdxframe_creatingavideofilter)  
[Adding configurability](videofilt_vdxframe_addingconfigurability)  
[Adding script support](videofilt_vdxframe_addingscriptsupport)  

## Input drivers

[Introduction](inputdrv_introduction)  
[What's new](inputdrv_whatsnew)  
[Autodetect](inputdrv_autodetect)  
[Direct mode](inputdrv_directmode)  
[Video frames vs. samples](inputdrv_videoframesvssamples)  
[Video decodint model](inputdrv_videodecodingmodel)  
[Video decoder](inputdrv_videodecoder)  

------------------------------------------------------------------------

Copyright (C) 2007-2012 Avery Lee.
