# VCBase - Scene State Methods

### [get_playback_state(vcserver)](#get_playback_statevcserver)
### get_play_fps(vcserver)
### set_frame(vcserver, frame)
### set_playback_range(vcserver, start, end)
### start_playback(vcserver, forward)
### stop_playback(vcserver)

***

### get_playback_state(vcserver)
```
Must Return the playback state of the scene as a tuple or list
in the following order: (current_frame, range_start, range_end)
* current_frame (float) - The current frame number.
* range_start (float) - Animation range start frame number.
* range_end (float) - Animation range end frame number.

Parameters
----------
vcserver : virtucamera.VCServer object
    Instance of virtucamera.VCServer calling this method.

Returns
-------
tuple or list of 3 floats
    playback state as (current_frame, range_start, range_end)
```

***

### get_play_fps(vcserver)
```
Must return a float value with the scene playback rate
in Frames Per Second.

Parameters
----------
vcserver : virtucamera.VCServer object
    Instance of virtucamera.VCServer calling this method.

Returns
-------
float
    scene playback rate in FPS.
```