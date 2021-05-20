### `class` virtucamera.VCBase

Abstract base class that must be overloaded to implement most of its methods, where each method is dedicated to set or get some specific data related to the scene, the cameras, viewport capturing, server feedback, and custom script calling.

As a recommendation, you can copy the class definition from [vc_base.py](https://github.com/shycats/PyVirtuCamera/blob/main/virtucamera/vc_base.py) and paste it in your own file to start overloading it, each method is documented there. Then don't forget to change the class name and make it inherit from virtucamera.VCBase

Methods in this class will be called asyncronously from [`virtucamera.VCServer`](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer) as needed.

All methods will always receive the instance of [`virtucamera.VCServer`](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer) that is calling them as the second argument, `vcserver`, that can be used to access the server API as needed.

* [Scene State Methods](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Scene-State-Methods)
* [Camera Methods](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Camera-Methods)
* [Viewport Methods](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Viewport-Methods)
* [Server/App Feedback Methods](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Server-Feedback-Methods)
* [Custom Script Methods](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase-Custom-Script-Methods)