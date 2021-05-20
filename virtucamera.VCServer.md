### `class` virtucamera.VCServer

This class is the core of PyVirtuCamera.

It takes care of asyncronously calling your [`virtucamera.VCBase`](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase) code when needed, it captures the viewport, encodes it, and handles network communication with the app.

Provides methods to start and stop the server, generate a QR Code for easy app connections, and to setup how the viewport is captured.

* [Methods](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods)
* [Attributes](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Attributes)
<br>

### Creating virtucamera.VCServer object
##### virtucamera.VCServer( [platform](#platform--str), [plugin_version](#plugin_version--tuple-of-3-int), [vcbase](#vcbase--virtucameravcbase-object), [event_mode](#event_mode--int), [main_thread_func](#main_thread_func--function-optional)=None, [python_executable](#python_executable--str-optional)=None )
```
Returns
-------
    instance of virtucamera.VCServer
```
<br>

##### platform : _str_
```
    Name of the DCC software where this code is running (e.g. 'Blender')
```
<br>

##### plugin_version : _tuple of 3 int_
```
    Version of the plug-in making use of this API
    as (major, minor, patch).
```
<br>

##### vcbase : _virtucamera.VCBase object_
```
    Instance of a class overloading virtucamera.VCBase,
    this is the way to provide code which carries out especific
    tasks in your DCC software, like setting the camera transform
    or getting the current frame. Methods of this class will be
    called asyncronously when needed.
```
> Related: [virtucamera.VCBase](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase)

<br>

##### event_mode : _int_
```
    Two modes are provided for calling the methods of
    virtucamera.VCBase asyncronously:

    * VCServer.EVENTMODE_PUSH - It just calls virtucamera.VCBase
        methods from a separate thread. This can be a problem if
        the DCC API methods are not thread-safe, leading to crashes
        and hangs. Some DCCs like Maya provide a function to safely
        execute code from a separate thread in the main thread.
        see the 'main_thread_func' parameter.

    * VCServer.EVENTMODE_PULL - You will be responsible to call
        VCServer.execute_pending_events() regularly from
        the main thread. This is usefull when the DCC software
        provides a way to register a timer that will call a function
        at regular intervals. You have to set the interval really low,
        less than 0.016 seconds (60FPS) or even zero if it's allowed
        without blocking, as setting a value too high will lead to
        low framerates and high latency.
```
> Related: [virtucamera.VCBase](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase) ||| ['main_thread_func' parameter](#main_thread_func--function-optional) ||| [VCServer.execute_pending_events()](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer-Methods#execute_pending_events)

<br>

##### main_thread_func : _function, optional_
```
    If you are using 'event_mode' VCServer.EVENTMODE_PUSH and the
    DCC API functions being used in your implementation of
    virtucamera.VCBase are not thread-safe, you can provide a function
    that safely executes code in the main thread when called from a
    separate thread. This function must take a Python callable object
    such as a function as the first argument, and extra arguments
    that are passed on to the callable object when it is run.
    An example of such a function would be Maya's
    maya.utils.executeInMainThreadWithResult()
```
> Related: [virtucamera.VCBase](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase) ||| ['event_mode' parameter](#event_mode--int) ||| [maya.utils.executeInMainThreadWithResult()](https://knowledge.autodesk.com/support/maya/learn-explore/caas/CloudHelp/cloudhelp/2015/ENU/Maya/files/Python-Python-and-threading-htm.html)

<br>

##### python_executable : _str, optional_
```
    Only on Windows. Absolute path to the Python executable file of
    the DCC software. This is needed to capture and encode the viewport
    image stream in a parallel process. It will try to guess the path if
    it's not provided, but this may not always work and it's better to
    provide it explicitly. This is usually a python.exe
    file in the /bin or /python/bin folder under the DCC software
    installation path, but there are other variants
    like mayapy.exe in the case of Maya. A system Python installation
    can also be used as far as it's the same major and minor Python 
    version as the one used in the DCC software.
```