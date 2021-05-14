### `class` virtucamera.VCServer

This class is the core of PyVirtuCamera.

It takes care of asyncronously calling your `virtucamera.VCBase` code when needed, it captures the viewport, encodes it, and handles network communication with the app.

Provides methods to start and stop the server, generate a QR Code for easy app connections, and to setup how the viewport is captured.

* [Methods](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods)
* [Attributes](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Attributes)
<br>

### Creating virtucamera.VCServer object
##### virtucamera.VCServer(platform, plugin_version, vcbase, event_mode, main_thread_func=None, python_executable=None)
