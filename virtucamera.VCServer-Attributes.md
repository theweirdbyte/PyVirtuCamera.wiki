```
SERVER_VERSION : tuple of 3 int
    version of PyVirtuCamera as (major,minor,patch)
    
is_event_loop_running : bool
    True while the server is running, from the moment the server
    is started with VCServer.start_serving() to the moment the
    server is completely stopped, when VCBase.server_did_stop()
    is called. When VCServer is created with VCServer.EVENTMODE_PULL,
    VCServer.execute_pending_events() must be called
    regularly while VCServer.is_event_loop_running is True.

current_camera : str
    The name of the camera currently selected in VirtuCamera app.

capture_mode : int
    Mode to be used for capturing the viewport. One of:
        * VCServer.CAPMODE_SCREENSHOT
        * VCServer.CAPMODE_BUFFER
        * VCServer.CAPMODE_BUFFER_POINTER

    See VCServer.set_capture_mode() and VCBase.capture_will_start()
    for more details.

capture_format : int
    Pixel format when a buffer is used. One of:
        * VCServer.CAPFORMAT_UBYTE_RGB
        * VCServer.CAPFORMAT_UBYTE_BGR
        * VCServer.CAPFORMAT_UBYTE_RGBA
        * VCServer.CAPFORMAT_UBYTE_BGRA

    See VCServer.set_capture_mode() and VCBase.capture_will_start()
    for more details.

capture_width : int
    Horizontal size of the captured image in pixels.

capture_height : int
    Vertical size of the captured image in pixels.

use_vflip : bool
    True if vertical flip of the viewport video feed
    is enabled, False otherwise.

is_stopping : bool
    True while the server is shutting down all its processes
    after VCServer.stop_serving() is called.

is_serving : bool
    True whule the server is open to incomming connections
    from the app.

is_connected : bool
    True while an app is connected to the server.

is_capturing : bool
    True during a viewport video capture session.

server_port : int
    Port where the server is listening for incomming connections
    after calling VCServer.start_serving()

client_ip : str
    Network address of the client app connected to the server.

client_port : int
    Network port of the client app connected to the server.
```