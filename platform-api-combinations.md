* ms windows
    * wgl + gl
    * wgl + gles (using gl compatibility profile)  
    no gles lib includes with windows, but recent drivers probably allow creating a gles context using normal GL lib
    * vulkan
    * d3d?
    * angle + gles?
* linux
    * (Xlib + glx) | (xlib + egl) | (drm + egl) | (xcb + glx)? | (xcb + egl)? | (wayland + egl)?
        * gl
        * gles (using gl compatibility profile)
        * gles (using libGLESv2)  
        embedded GPUs probably only support gles, so we need to use libGLESv2 for those. Due to ffi limitations, we can't load cl-opengl for both libGLESv2 and libGL, so need separate options to specify which we want.
        * openvg?
    * xlib + vulkan
    * xcb + vulkan?
    * drm + vulkan?
* osx
    * gl
    * moltenvk
    * metal?
    * gles?
* android
    * egl + gles
    * ? + vulkan