goals:

* more host APIs
    * X/xlib
    * X/xcb?
    * windows
    * linux drm
    * OSX
    * android?
    * wayland?
    * direct x protocol without ffi to xlib/xcb?

* interaction with host
    * compositors
    * hiDPI stuff

* more rendering APIs
    * opengl
    * vulkan
    * gles
    * "just let me write values into a buffer"
    * metal?
    * directx?

* more features
    * simple "just write pixels" api  
        fast 'write pixel' macros that write to mapped gl buffer or whatever, or maybe a lisp array that gets copied on page flip?
    * simple (glut-level) menu system?  
        (m)sdf font (user replaceable for wider char-set if needed, or maybe runtime generated from ttf?)

* better input handling
    * tablets
    * touchpads
    * joysticks/gamepads?
    * internationalization?
    * input methods?

* refactoring
    * separate packages for FFI bindings so they can be used by other projects
        * autogenerate FFI where possible?
        * more complete FFI bindings, even for things glop2 doesn't need