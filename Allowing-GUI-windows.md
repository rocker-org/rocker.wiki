By default, docker cannot display GUI windows, such as the native R plot window.  This can be addressed by linking the graphics device of the host machine.  At this time, this is most straight-forward by linking the X11 graphics system on a linux machine.  We are not familiar with nor have tested any workarounds for other operating systems using boot2docker.

Further discussion of this can be found in rocker [issue #122](https://github.com/rocker-org/rocker/issues/122)

## Linux hosts

See [this stackoverflow answer](http://stackoverflow.com/a/25280523/258662) for a current work-around.  Note the need for the XAuthority file on newer platforms (e.g. ubuntu >= 15.04).  