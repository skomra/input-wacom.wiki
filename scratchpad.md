Overview:
---------
Wayland is the technical term for a display server protocol. Wayland is also used loosely to refer to the project in general and the transition away from the Xorg rendering system and many of its legacy codepaths.

GNOME adopted in ...

For users:
----------
While Canonical's Mir was originally intended as another alternative to Xorg, Ubuntu's adoption of Wayland has demonstrated a consensus forming around Wayland.
Application suppport for Wacom devices is in its early stages on Wayland. Gimp... Krita ...

Many applications will offer support for Wayland display servers through the XWayland, an implementation of an X server running on the Wayland protocol.


For Developers:
---------------
Functionality of our xf86-input-wacom driver has been replaced by libinput under the Wayland project.

If you would like to start working with the reference implementation of the Wayland protocol (Weston) 


The following links offer different strategies for building Weston:

* https://blogs.s-osg.org/kick-waylands-tires-wayland-build-tools/
* https://github.com/wespelee/Wayland/blob/master/wayland-build-fedora.sh
* https://cgit.freedesktop.org/wayland/wayland-build-tools/tree/README
* https://wayland.freedesktop.org/building.html

To start, we would recommend building Weston in a user directory (and starting from a VT terminal[A]) as opposed to replacing your system's existing display server.

[A] Note that VT terminal numbering has changed in Ubuntu with the switch to Wayland- https://askubuntu.com/questions/979027/how-do-i-switch-between-console-mode-and-gui-in-17-10