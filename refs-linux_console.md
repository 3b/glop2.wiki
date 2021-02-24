### misc notes/links/etc about how to use drm/gbm/egl/libinput/logind/etc for doing graphics on linux (and probably some other *nix) without X/Wayland/whatever

#### general:

* https://github.com/dvdhrm/docs/tree/master/drm-howto
* https://github.com/eyelash/tutorials
* https://github.com/ds-hwang/gbm_es2_demo
##### CL specific

* https://github.com/malcolmstill/ulubis-drm-gbm
* https://github.com/malcolmstill/cepl.drm-gbm
* https://github.com/malcolmstill/cl-wayland

#### Permissions

With logind, as long as you have control of a `seat`, you should be able to use `TakeDevice` to open any devices accessible to that seat. Some might also be accessible with `open`, but looks like not all are.

#### DRM

##### vsync / no vsync:

* single-buffer no vsync = single buffer, no drm swap?
* double-buffer, swap tear = allocate new buffers, swap with drmModeSetCrtc? (or swap with drmModePageFlip with async flag if supported)
* double-buffer = allocate new buffers, swap with drmModePageFlip, with event flag. Wait for event before flipping again
    eglSwapBuffers after event, before flip

#### GBM

#### EGL

* http://www.khronos.org/registry/EGL/
* http://www.khronos.org/registry/EGL/specs/eglspec.1.4.pdf
* http://www.khronos.org/registry/EGL/specs/eglspec.1.5.withchanges.pdf

#### libinput

* https://wayland.freedesktop.org/libinput/doc/latest/index.html
* https://wayland.freedesktop.org/libinput/doc/latest/api/
* https://gitlab.freedesktop.org/libinput/libinput/

#### logind

* https://www.freedesktop.org/software/systemd/man/org.freedesktop.login1.html

* close FD before calling ReleaseDevice on it?

#### misc

* https://cgit.freedesktop.org/
* https://gitlab.freedesktop.org/explore

##### running something at login:

* disable X or wayland or whatever `sudo systemctl disable lightdm`

* configure getty to automatically login `sudo systemctl edit getty@tty1`

```
[Service]
ExecStart=
ExecStart=-/sbin/agetty --autologin username --noclear %I
```

* detect tty in `.profile` or similar and run something

```sh
tty=`ps -p $$ -o tty=`
if [ "$tty" = tty1 ]; then
    ~/bin/foo > ~/debug-log 2>&1
fi
```

### specific hardware
* https://01.org/linuxgraphics/gfx-docs/drm/gpu/index.html

### todo: non-systemd version
