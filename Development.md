# Features

* C style OOP
* Use GLib types

# Packages

* libgstreamer1.0-dev
* libgstreamer-plugins-base1.0-dev
* autoconf
* automake
* libtool

# Template

[Templates for applications and plugins](https://gitlab.freedesktop.org/gstreamer/gst-template/)
```
gst-template
│  .gitmodules
│  COPYING.LIB
│  COPYING.MIT
│  README
│
├─gst-app		Template for application
│  │  .gitignore
│  │  AUTHORS
│  │  autogen.sh
│  │  ChangeLog
│  │  configure.ac
│  │  COPYING
│  │  Makefile.am
│  │  NEWS
│  │  README
│  │
│  └─src
│          gst-app.h		application header file
│          main.c		application main function
│          play.h
│          play.c		playbin audio-sink=autoaudiosink video-sink=autovideosink
│          Makefile.am
│
└─gst-plugin		Template for plugin
    │  .gitignore
    │  AUTHORS
    │  autogen.sh
    │  ChangeLog
    │  configure.ac
    │  COPYING
    │  Makefile.am
    │  NEWS
    │  README
    │
    ├─src
    │      gstplugin.h		template header file
    │      gstplugin.c		template source file
    │      Makefile.am
    │
    └─tools
            make_element	Create boilerplate code.(In recent trends, use gst-element-maker ?)
```

# Debug

[Debugging tools](https://gstreamer.freedesktop.org/documentation/tutorials/basic/debugging-tools.html)

* `GST_DEBUG` -> output debug log.
* `GST_DEBUG_DUMP_DOT_DIR` -> output pipeline dot file.

# Application

## Event

* [gst_pad_send_event](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstPad.html#gst-pad-send-event) method

# Plugin

[GStreamer Writer's Guide](https://gstreamer.freedesktop.org/documentation/plugin-development/)

## State

* [What are states?](https://gstreamer.freedesktop.org/documentation/plugin-development/basics/states.html)
* [States](https://gstreamer.freedesktop.org/documentation/design/states.html)

`NULL` <-> `READY` <-> `PAUSED` <-> `PLAYING`

## Base class

[Pre-made base classes](https://gstreamer.freedesktop.org/documentation/plugin-development/element-types/base-classes.html)

* [GstBaseSink](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer-libs/html/GstBaseSink.html)
* [GstBaseSrc](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer-libs/html/GstBaseSrc.html)
* [GstBaseTransform](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer-libs/html/GstBaseTransform.html)
* [GstBaseParse](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer-libs/html/GstBaseParse.html)

## Buffer

### Memory management

[Memory allocation](https://gstreamer.freedesktop.org/documentation/plugin-development/advanced/allocation.html)

* [gst_allocator_find](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstAllocator.html#gst-allocator-find) method finds `GstAllocator` by name.
* `GstAllocator` creates `GstMemory`(s) using [gst_allocator_alloc](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstAllocator.html#gst-allocator-alloc) method.(if `GstAllocator` is NULL then allocate from default allocator.)
* `GstBuffer` has `GstMemory`(s).
* `GstBuffer` has a owner `GstBufferPool`.
* `GstBufferPool` has a `GstAllocator`.

#### Negotiate allocation between upstream and downstream elements

1. (upstream) Create query using [gst_query_new_allocation](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstQuery.html#gst-query-new-allocation) method.
2. (upstream) Dispatch query from src pad to sink pad using [gst_pad_peer_query](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstPad.html#gst-pad-peer-query) method.
3. (downstream) Receive `GST_QUERY_ALLOCATION` query with sink pad.
4. (downstream) Suggest `GstMeta`, `GstBufferPool` and `GstAllocator` using [gst_query_add_*](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstQuery.html) method.(set [GST_PAD_SET_PROXY_ALLOCATION](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstPad.html#GST-PAD-SET-PROXY-ALLOCATION:CAPS) if needed.)
5. (upstream) Decide `GstMeta`, `GstBufferPool` and `GstAllocator` using [gst_query_parse_nth_*](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstQuery.html) method.

#### Derived class of GstAllocator

* [GstDmaBufAllocator](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-dmabuf.html) -> Linux dma-buf memory
* [GstFdAllocator](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-fdmemory.html) -> fd backed memory
* [GstGLBufferAllocator](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-GstGLBuffer.html), [GstGLMemoryAllocator](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-GstGLMemory.html), [GstGLRenderbufferAllocator](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-GstGLRenderbuffer.html) -> GL memory

#### Derived class of GstBufferPool

* [GstVideoBufferPool](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/gst-plugins-base-libs-GstVideoPool.html)
* [GstGLBufferPool](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-base-libs/html/GstGLBufferPool.html)

## Event

* [gst_pad_push_event](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstPad.html#gst-pad-push-event) method

## Type

* Dynamically
* Statically

[Dynamically or Statically](https://gstreamer.freedesktop.org/documentation/application-development/appendix/compiling.html)

## Multithreading

* `pull-based` -> start a thread to start pulling from sink pad.
* `push-based` -> start a thread to start pushing on source pad.
* `GstPad` has a `GstTask`.

[Threads](https://gstreamer.freedesktop.org/documentation/application-development/advanced/threads.html)

# Android

[Installing for Android development](https://gstreamer.freedesktop.org/documentation/installing/for-android-development.html)

[Android tutorials](https://gstreamer.freedesktop.org/documentation/tutorials/android/)

1. Source code is [examples/tutorials/android](https://gitlab.freedesktop.org/gstreamer/gst-docs/).
2. Add **gstAndroidRoot** in gradle.properties.
3. ~~Update the following in build.gradle each projects. ([Bug 797070](https://bugzilla.gnome.org/show_bug.cgi?id=797070))~~

## GStreamer binaries

[prebuilt binaries](https://gstreamer.freedesktop.org/data/pkg/android/)

`<ABI>/share/gst-android`
* [data/ndk-build](https://gitlab.freedesktop.org/gstreamer/cerbero/)
* [sys/androidmedia](https://gitlab.freedesktop.org/gstreamer/gst-plugins-bad/)

### Plugin

Statically plugin only.

```
<ABI>/share/gst-android/ndk-build/plugins.mk

<ABI>/lib/gstreamer-1.0/libgst<PLUGIN>.a
```