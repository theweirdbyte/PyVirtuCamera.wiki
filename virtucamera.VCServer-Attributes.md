All attributes are read-only

* [SERVER_VERSION](#server_version--tuple-of-3-int)
* [is_event_loop_running](#is_event_loop_running--bool)
* [current_camera](#current_camera--str)
* [capture_mode](#capture_mode--int)
* [capture_format](#capture_format--int)
* [capture_width](#capture_width--int)
* [capture_height](#capture_height--int)
* [use_vflip](#use_vflip--bool)
* [is_stopping](#is_stopping--bool)
* [is_serving](#is_serving--bool)
* [is_connected](#is_connected--bool)
* [is_capturing](#is_capturing--bool)
* [server_port](#server_port--int)
* [client_ip](#client_ip--str)
* [client_port](#client_port--int)

***


##### SERVER_VERSION : _tuple of 3 int_
```
    version of PyVirtuCamera as (major,minor,patch)
```
<br>

##### is_event_loop_running : _bool_
```
    True while the server is running, from the moment the server
    is started with VCServer.start_serving() to the moment the
    server is completely stopped, when VCBase.server_did_stop()
    is called. When VCServer is created with VCServer.EVENTMODE_PULL,
    VCServer.execute_pending_events() must be called
    regularly while VCServer.is_event_loop_running is True.
```
> Related: [VCServer.start_serving()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#start_serving-port-) ||| [VCServer.stop_serving()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#stop_serving) ||| [VCBase.server_did_stop()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Server-Feedback-Methods#server_did_stop-vcserver-) ||| [VCServer.execute_pending_events()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#execute_pending_events)

<br>

##### current_camera : _str_
```
    The name of the camera currently selected in VirtuCamera app.
```
<br>

##### capture_mode : _int_
```
    Mode to be used for capturing the viewport. One of:
        * VCServer.CAPMODE_SCREENSHOT
        * VCServer.CAPMODE_BUFFER
        * VCServer.CAPMODE_BUFFER_POINTER

    See VCServer.set_capture_mode() and VCBase.capture_will_start()
    for more details.
```
> Related: [VCServer.set_capture_mode()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#set_capture_mode-capture_mode-capture_formatnone-) ||| [VCBase.capture_will_start()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Viewport-Methods#capture_will_start-vcserver-)

<br>

##### capture_format : _int_
```
    Pixel format when a buffer is used. One of:
        * VCServer.CAPFORMAT_UBYTE_RGB
        * VCServer.CAPFORMAT_UBYTE_BGR
        * VCServer.CAPFORMAT_UBYTE_RGBA
        * VCServer.CAPFORMAT_UBYTE_BGRA

    See VCServer.set_capture_mode() and VCBase.capture_will_start()
    for more details.
```
> Related: [VCServer.set_capture_mode()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#set_capture_mode-capture_mode-capture_formatnone-) ||| [VCBase.capture_will_start()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Viewport-Methods#capture_will_start-vcserver-)

<br>

##### capture_width : _int_
```
    Horizontal size of the captured image in pixels.
```
> Related: [VCServer.set_capture_resolution()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#set_capture_resolution-width-height-)

<br>

##### capture_height : _int_
```
    Vertical size of the captured image in pixels.
```
> Related: [VCServer.set_capture_resolution()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#set_capture_resolution-width-height-)

<br>

##### use_vflip : _bool_
```
    True if vertical flip of the viewport video feed
    is enabled, False otherwise.
```
> Related: [VCServer.set_vertical_flip()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#set_vertical_flip-use_vflip-)

<br>

##### is_stopping : _bool_
```
    True while the server is shutting down all its processes
    after VCServer.stop_serving() is called.
```
> Related: [VCServer.stop_serving()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#stop_serving) ||| [VCBase.server_did_stop()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Server-Feedback-Methods#server_did_stop-vcserver-)

<br>

##### is_serving : _bool_
```
    True while the server is open to incomming connections
    from the app.
```
> Related: [VCServer.start_serving()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#start_serving-port-)

<br>

##### is_connected : _bool_
```
    True while an app is connected to the server.
```
<br>

##### is_capturing : _bool_
```
    True during a viewport video capture session.
```
> Related: [VCBase.capture_will_start()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Viewport-Methods#capture_will_start-vcserver-) ||| [VCBase.capture_did_end()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Viewport-Methods#capture_did_end-vcserver-)

<br>

##### server_port : _int_
```
    Port where the server is listening for incomming connections
    after calling VCServer.start_serving()
```
> Related: [VCServer.start_serving()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#start_serving-port-)

<br>

##### client_ip : _str_
```
    Network address of the client app connected to the server.
```
<br>

##### client_port : _int_
```
    Network port of the client app connected to the server.
```