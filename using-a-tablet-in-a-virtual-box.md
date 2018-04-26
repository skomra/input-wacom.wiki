0. If you're going to build a kernel you'll want at lest 32gb of disk space for the virtual disk
1. (especially on centos) do a full upgrade
2. install kernel packages (ex on centos kernel-devel and kernel-headers)
3. Install guest additions
$ sudo usermod -a -G vboxusers $USER
$ sudo reboot