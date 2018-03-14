Overview:
---------
Wayland is the technical term for a display server protocol. Wayland is also used loosely to refer to the project in general and the transition away from the Xorg rendering system and many of its legacy components.

For users:
----------
While Canonical's Mir was originally intended as another alternative to Xorg, Ubuntu's adoption of Wayland has demonstrated a consensus forming around Wayland in the Linux community.

****Application Support for Wayland:****

In release 3.24, GNOME added Wayland support for Wacom settings and tablet handling<sup>[*](#GNOME)</sup>. 

However, as a practical matter, applications that use Wacom devices are still at work on support for Wayland. Krita has postponed support for Wayland until at least 2019 <sup>[*](#Krita)</sup>. GIMP still lacks full Wayland support <sup>[*](#GIMP)</sup>.

****Switching back to Xorg:****

The good news is that most distributions that ship with Wayland as the default support switching back to the Xorg display server. On many distributions you can accomplish this by selecting an option at the login screen. See [this example](https://askubuntu.com/questions/961304/how-do-you-switch-from-wayland-back-to-xorg-in-ubuntu-17-10) for how to switch on Ubuntu 17.10.

For Developers:
---------------
Functionality of our xf86-input-wacom driver has been replaced by libinput under the Wayland project.

If you would like to test with the reference implementation of the Wayland protocol (Weston), the following links offer different strategies for building Weston:

* https://blogs.s-osg.org/kick-waylands-tires-wayland-build-tools/
* https://github.com/wespelee/Wayland/blob/master/wayland-build-fedora.sh
* https://cgit.freedesktop.org/wayland/wayland-build-tools/tree/README
* https://wayland.freedesktop.org/building.html

To start, we would recommend building Weston in a user directory (and starting from a VT terminal<sup>[*](#Tangent)</sup>) as opposed to replacing your system's existing display server.

Footnotes:
----------
<a name="GNOME">GNOME</a>: https://help.gnome.org/misc/release-notes/3.24/

<a name="Krita">Krita</a>: https://krita.org/en/about/krita-roadmap-2017-2019/

<a name="GIMP">GIMP</a>: https://www.gimp.org/news/2017/12/12/gimp-2-9-8-released/

<a name="Tangent">Tangent: Note that VT terminal numbering has changed in Ubuntu with the switch to Wayland</a>: https://askubuntu.com/questions/979027/how-do-i-switch-between-console-mode-and-gui-in-17-10