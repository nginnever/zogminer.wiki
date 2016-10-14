## Install AMD Drivers

Setup OpenCL/OpenGL runtime and devel:

```
$ sudo dnf install opencl-* ocl-icd clinfo clpeak mesa-libGL mesa-libGL-devel
```

Setup Xorg on headless fedora server:

```
$ sudo dnf install xorg-x11-server-Xorg xorg-x11-server-common xorg-x11-drv-dummy
$ sudo reboot
```

Xorg Server required to be running, for headless server see below.

Required packages to build radeon-crimson drivers:

```
$ sudo dnf install kmod redhat-lsb kernel-headers
```

Download AMD Crimson driver:

[[AMD Download||http://support.amd.com/en-us/download/desktop?os=Linux+x86]]

Extract drivers:

```
$ unzip radeon-crimson-15.12-15.302-151217a-297685e.zip
$ cd fglrx-15.302
```

Clone fglrx-for-Fedora github patch helper:

```
$ git clone https://github.com/imageguy/fglrx-for-Fedora/
```

Copy files to current directory (fglrx-15.302):

```
$ cp fglrx-for-Fedora/* .
```

Use do_install script to patch fglrx and run installer:

```
$ chmod +x do_install
$ ./do_install
```

When asked, select option 2 - Install Driver 15.302.

Select Recommended for class of installation.

Wait for install to finish.

Last the kernel modules will be built (this may take a while).


Don't forget to reboot!

```
$ sudo reboot
```
