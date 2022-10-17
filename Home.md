goals:

* more host APIs
    * X
        * xlib
        * xcb?
        * direct x protocol without ffi to xlib/xcb?
    * windows
    * linux drm
    * OSX
    * android?
    * wayland?

* interaction with host
    * compositors
    * hiDPI stuff
    * monitor count, layout, refresh rate, etc queries
    * high-res clock/timing?
    * better access to OS structures/handles/etc for passing to other FFI libs
    * VR APIs? (not sure if anything specific is needed here, aside from maybe access to os-level objects?)
    * option to wait on user objects (FDs or whatever platform uses) while waiting for window system events

* more rendering APIs
    * opengl (+ better support for multiple contexts)
    * vulkan
    * gles
    * "just let me write values into a buffer"
    * openvg?
    * metal?
    * directx?

* more features
    * 'loopback'/'nested' backend  
        run under another glop app, host provides a texture and sends input events to nested app
    * simple "just write pixels" api  
        fast 'write pixel' macros that write to mapped gl buffer or whatever, or maybe a lisp array that gets copied on page flip?
    * simple (glut-level) menu system?  
        (m)sdf font (user replaceable for wider char-set if needed, or maybe runtime generated from ttf?)

* better input handling
    * tablets
    * touchpads
    * hotplug
    * (x.org) Xinput2 stuff?
    * (ms) Xinput stuff?
    * joysticks/gamepads?
    * internationalization?
    * input methods?

* better control of which features are built/loaded  
    for example on linux, picking X vs DRM, glx vs egl, etc

* refactoring
    * separate packages for FFI bindings so they can be used by other projects
        * autogenerate FFI where possible?
        * more complete FFI bindings, even for things glop2 doesn't need

* other libs to look at for ideas:
   * potential users  
    bodge, first-light, trial, mcclim
   * non-lisp libs  
    sdl2, glfw, glfm, imgui, nanogui, glut
   * potential things to use  
    cl-egl, cl-wayland, cl-drm, cl-gbm, cl-xkb
   * misc  
    ulubis

* things to layer on top of it
    * immediate mode GUI lib  
    probably mostly independent project, but add hooks to integrate easily
    * mcclim backend
    * CAPI-like API
    * something like [graphics.h](https://web.stanford.edu/class/archive/cs/cs106b/cs106b.1126/materials/cppdoc/graphics.html) or [BGI](https://en.wikipedia.org/wiki/Borland_Graphics_Interface)
    * graphical 'terminal emulation' lib (more like [bearlibterm](http://foo.wyrd.name/en:bearlibterminal) than actual terminal emulator, but hook 3bst up to it also)
    * something like [squeak morphic](https://wiki.squeak.org/squeak/6514) [self version](https://ftp.squeak.org/docs/Self-4.0-UI-Framework.pdf)?