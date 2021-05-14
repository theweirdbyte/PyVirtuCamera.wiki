## Welcome to the PyVirtuCamera wiki!

PyVirtuCamera is a Python module API to create VirtuCamera plug-ins.

It has two main classes, [`virtucamera.VCServer`](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCServer) and [`virtucamera.VCBase`](https://github.com/shycats/PyVirtuCamera/wiki/virtucamera.VCBase). The first one provides the methods to handle communication with the app, the second one is an abstract base class that must be overloaded to implement most of its methods, where each method is dedicated to set or get some specific data related to the scene, the cameras, viewport capturing, server feedback, and custom script calling.