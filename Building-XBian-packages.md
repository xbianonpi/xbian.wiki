_this workflows and tools delivered by XBian are still under testing/development. structures, commands, requirement may change anytime without prior notice. if inconsistence is found or bug within scripts it has to be reported as for any other XBian component at [git's issue tracker](https://github.com/xbianonpi/xbian/issues). at this very moment not all XBian repositories have been converted to the new structure. as the toolchain matures, we are adding more repositories_

XBian actually only contains a small set of applications and tools presented to the user under the form of [`deb`](https://en.wikipedia.org/wiki/Deb_(file_format)) packages, installable on top of a [Debian](https://en.wikipedia.org/wiki/Debian)-based GNU/Linux distribution:
* [Raspbian](http://www.raspbian.org) (_stable_ version, named Wheezy), the leading Debian-based GNU/Linux distribution optimized for the [Raspberry Pi](http://www.raspberrypi.org);
* Debian (_testing_ version, named Jessie) for [SolidRun's CuBox-i](http://cubox-i.com).

All of the CuBox-i devices are supported: Solo, Dual Lite, Dual, Quad and even the HummingBoard.

Until decided otherwise, as you may have noticed the 2 platforms use different Debian versions.

Fortunately both [ARM architectures](https://en.wikipedia.org/wiki/ARM_architecture#32-bit_architecture), ARMv6 for the Raspberry Pi and ARMv7 (i.MX6) for CuBox-i, are binary-compatible, so there's no need to compile each binary twice. It's only needed in case the target systems use different [libraries](https://en.wikipedia.org/wiki/Library_(computing)) so the binary would be linked wrong.

### Repositories
All of XBian's packages have their own repository. Each repository contains all the necessary build configuration, patches and scripts to allow easy building and deployment.
All packages follow the same structure and all can be processed automatically by XBian's build scripts located at [xbianonpi/xbian](https://github.com/xbianonpi/xbian).

### I wanna be a developer or create my own package
If you want to participate in the development of XBian (we'd be more than happy!) or just want to build a package for your own private use, that's _so_ easy:

1. you need a build system: any GNU/Linux is fine. CPU architecture is not relevant: x86_64, Sparc or even ARM).
  Only initial requirement is a connection to the Internet, git client tools installed. On Debian/Ubuntu and other deb-like distributions, git tools should be installable via:
```
apt-get install git
```

2. once installed, let's clone xbianonpi/xbian repository. it contains XBian scripts to deploy build environment, build single XBian components or even create ready to use XBian Images. Let's do
```
git clone https://github.com/xbianonpi/xbian; cd xbian
```

3. before we can start building any particular package/component, we need to prepare build environment. mostly compiler, development libraries. this will be created automatically, we just need to specify what targets we wan't to build later - if we are interested in Raspberry development, the platform will be **armhfwheezy** , if Cubox-i is desired, then **armhfjessie**.
```
cd xbian-prep-root; ./run.me --arch [platform]
```
in case we have use for both, we can omit the the parameter and just ```./run.me``` will prepare both.
(each build environment will take approx 700M-1G of space). 

4. now that we have build system, we can clone specific package recipes and start the build. let's return back into **xbianonpi/xbian** root directory and clone XBian repository of our interest (for instance XBMC). 
```
cd ..; git clone https://github.com/xbianonpi/xbian-package-xbmc.git
```

5. once finished, let's build the default (Gotham branch).
```
cd xbian-package-xbmc; ./run.me --arch rpi --action build
```

6. finished package installable locally with dpkg is always moved into ./build/$arch directory. if we compiled for "rpi", all will look like this.
```
dpkg -i ./build/rpi/xbian-package-xbmc.deb
```

the behaviour of the scripts can be set in many ways through config files which are part of build package (nit the scripts), but by default they come preconfigured for following actions:
       a) original sources are cloned locally
       b) XBian patches and changes are applied
       c) sources are preconfigured & configured with XBian's settigs
       d) sources are build
       e) binaries are 'installed' into package template dir
       f) package is build and compressed into single .deb file 


when building packages and ommiting --arch parameter, all preconfigured architectures and branches will be build. this varies from package to package, but in general minimum is "rpi" and "imx6". actual list of predefined configuration can be reviewed always under ./build directory (so in case of XBMC cloned into xbian-package-xbmc it would be
```
ls -la xian-package-xbmc/build
```

build scripts are able to utilise all available CPUs in the system for parallel building. to allow that, export MAKEFLAGS='-jX' where X the degree of parallel processes allowed. usually this is set to match number of CPUs so general approach would be for instance putting following line into ~/.profile
```
export MAKEFLAGS="-j$(grep -c processor /proc/cpuinfo )"
./run.me --arch rpi --action build
```

mk & anaconda 
2014