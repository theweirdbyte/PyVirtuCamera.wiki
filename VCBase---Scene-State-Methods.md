# VCBase - Scene State Methods

## `abstract` get_playback_state(vcserver)

Must Return the playback state of the scene as a tuple or list
in the following order: `(current_frame, range_start, range_end)`
* `current_frame` (float) - The current frame number.
* `range_start` (float) - Animation range start frame number.
* `range_end` (float) - Animation range end frame number.

### Parameters
`vcserver` : `virtucamera.VCServer` object
> Instance of `virtucamera.VCServer` calling this method.

### Returns
`tuple` or `list` of 3 `float`
> playback state as `(current_frame, range_start, range_end)`