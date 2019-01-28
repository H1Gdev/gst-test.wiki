# GStreamer

[GStreamer](https://gstreamer.freedesktop.org/)

~~[GStreamer Git](https://cgit.freedesktop.org/gstreamer/)~~<br>
[GStreamer Git](https://gitlab.freedesktop.org/gstreamer)

[GStreamer GitHub mirrors](https://github.com/GStreamer)

[Documentation](https://gstreamer.freedesktop.org/documentation/)

## Install

[Install](https://gstreamer.freedesktop.org/documentation/installing/)

# Foundation

[Foundations](https://gstreamer.freedesktop.org/documentation/application-development/introduction/basics.html)

```
Element -> Have one specific function.
 Source Element -> Element that has only Source Pad(s).
 Filter Element -> Element that has Source and Sink Pad(s).
 Sink Element   -> Element that has only Sink Pad(s).
Pad     -> Input/Output
 Sink Pad   -> Input
 Source Pad -> Output

Bin      -> Container element.
Pipeline -> Top-level bin. Provides a bus for application.

Link    -> Connect Source Pad and Sink Pad.(one to one)
```

```
Buffer
-> Content
-> Always travel downstream(from Source Pad to Sink Pad).
Event
-> Control
-> Can travel upstream and downstream.
Message
-> Can intercept synchronously from streaming thread context.
-> Can handle asynchronously from application thread context.
Query
```
![Communication](https://gstreamer.freedesktop.org/documentation/application-development/introduction/images/communication.png)

# Plugin

[GStreamer Plug-ins splitup](https://gstreamer.freedesktop.org/documentation/splitup.html)

* Core [gstreamer/plugins/elements](https://gitlab.freedesktop.org/gstreamer/gstreamer/)
* Base [gst-plugins-base](https://gitlab.freedesktop.org/gstreamer/gst-plugins-base/)
* Good [gst-plugins-good](https://gitlab.freedesktop.org/gstreamer/gst-plugins-good/)
* Ugly [gst-plugins-ugly](https://gitlab.freedesktop.org/gstreamer/gst-plugins-ugly/)
* Bad [gst-plugins-bad](https://gitlab.freedesktop.org/gstreamer/gst-plugins-bad/)

[List of Elements and Plugins](https://gstreamer.freedesktop.org/documentation/plugins.html)

```
Plugin
- Element(s)
  - Property(s)
  - Pad(s)
```

[Handy elements](https://gstreamer.freedesktop.org/documentation/tutorials/basic/handy-elements.html)


# Multithreading

* [Threads](https://gstreamer.freedesktop.org/documentation/application-development/advanced/threads.html)
* [Stream Status](https://gstreamer.freedesktop.org/documentation/design/stream-status.html)

```
application thread
--
streaming threads  -> some elements will start a thread for their data processing.
```

Use [Multithreading](https://gstreamer.freedesktop.org/documentation/tutorials/basic/handy-elements.html#multithreading) element in pipeline.

## Classes

* `GstTask` has a `GstTaskPool`.
* `GstTaskPool` is created by [gst_task_pool_new](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstTaskPool.html#gst-task-pool-new) method.
* set custom `GstTaskPool` using [gst_task_set_pool](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer/html/GstTask.html#gst-task-set-pool) method at `GST_STREAM_STATUS_TYPE_CREATE` message in application if needed.
