# Basic

## How to initialize GStreamer?
 using [gst_init](https://gstreamer.freedesktop.org/documentation/gstreamer/gst.html#gst_init)().

## How to quickly build a pipeline from a textual description?

using [gst_parse_launch](https://gstreamer.freedesktop.org/documentation/gstreamer/gstparse.html#gst_parse_launch)().

## How to create an automatic playback pipeline?
 using [playbin](https://gstreamer.freedesktop.org/documentation/playback/playbin.html#playbin).

## How to signal GStreamer to start playback?
 using [gst_element_set_state](https://gstreamer.freedesktop.org/documentation/gstreamer/gstelement.html#gst_element_set_state)().

## How to sit back and relax, while GStreamer takes care of everything?

using [gst_element_get_bus](https://gstreamer.freedesktop.org/documentation/gstreamer/gstelement.html#gst_element_get_bus)() and [gst_bus_timed_pop_filtered](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbus.html#gst_bus_timed_pop_filtered)().