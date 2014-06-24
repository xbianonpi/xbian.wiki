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

 Only requirements are a connection to the Internet, Git, [QEMU](http://www.qemu.org) and build tools for the ARM architecture;
2. create a build environment (_chroot_) for Raspbian Wheezy and/or Debian Jessie (see above);
3. clone xbianonpi/xbian repository
```git clone https://github.com/xbianonpi/xbian```
4. into cloned xbianonpi/xbian clone the appropriate repository from GitHub;
 ```cd xbian; git clone XXX```
5. in the directory where the repository was cloned, execute the **run.me** script.
 ```cd XXX; ./run.me --arch ARCH-TO-BUILD-FOR```

the behaviour of the scripts can be set in many ways through config files which are part of build package (nit the scripts), but by default they come preconfigured for following actions:
       a) original sources are cloned locally
       b) XBian patches and changes are applied
       c) sources are preconfigured & configured with XBian's settigs
       d) sources are build
       e) binaries are 'installed' into package template dir
       f) package is build and compressed into single .deb file 

We can prepare Wheezy & Jessie environments with help of debootstrap tool available for Debian and Ubuntu systems. 
```
apt-get install debootstrap qemu-user-static schroot kpartx parted btrfs-tools dosfstools u-boot-tools coreutils
```

then creating Wheezy env
```
debootstrap --no-check-gpg --arch armhf --foreign Wheezy ./armhfwheezy http://mirrordirector.raspbian.org/raspbian/
```
after packages are downloaded and command finishes, we have to finalise the install by unpacking and configuring all the packages. this is again handled automatically by debootstrap. just we need it to run in target arch environment via chroot.
```
cp /usr/bin/qemu-arm-static ./armhfwheezy/usr/bin
chroot ./armhfwheezy debootstrap/debootstrap --second-stage
```
this will install ~150-200mb of packages. we just need few more packages to install to be able later to compile any of XBian's packages. this we will install from upstream repositories and from XBian repository. 

to access upstream repo (in that first case raspberian/armhf/wheezy we edit /etc/apt/sources.list in the chroot ./armhfwheezy directory  again. we put 
```
deb http://mirrordirector.raspbian.org/raspbian/ wheezy main rpi
```
then we download and install xbian-package-repo (still in the chroot)
```
wget http://xbian.brantje.com/pool/stable/main/x/xbian-package-repo/xbian-package-repo_1.0.0_armhf.deb
dpkg -i xbian-package-repo_1.0.0_armhf.deb
rm xbian-package-repo_1.0.0_armhf.deb
apt-get update
```
now we are ready to install the other dev packages needed for development and compilation later. 
```
apt-get install xbian-package-cec xbian-package-libtag xbian-package-shairplay libafpclient-dev xbian-package-firmware autoconf  automake  autopoint  autoconf  automake  autopoint  autotools-dev  cmake  curl
debhelper default-jre gawk gperf libao-dev libasound2-dev libass-dev   libavahi-client-dev  libavahi-common-dev  libavcodec-dev  libavfilter-dev  libavformat-dev  libavutil-dev  libbluetooth-dev  libbluray-dev  libboost-dev  libboost-thread-dev  libbz2-dev  libcap-dev  libcdio-dev libgpg-error-dev
    libcurl4-gnutls-dev   libcwiid-dev  libdbus-1-dev  libenca-dev  libflac-dev  libfontconfig-dev  libfreetype6-dev  libfribidi-dev    libiso9660-dev  libjasper-dev  libjpeg-dev  libltdl-dev  liblzo2-dev
  libmad0-dev  liblockdev1-dev libmicrohttpd-dev  libmodplug-dev  libmpcdec-dev  libmpeg2-4-dev  libmysqlclient-dev  libnfs-dev  libogg-dev  libpcre3-dev  libplist-dev  libpng12-dev   libpng-dev  libpostproc-dev  libpulse-dev  librtmp-dev  libsamplerate-dev libafpclient-devv  libsmbclient-dev  libsqlite3-dev  libssh-dev  libssl-dev  libswscale-dev  libtiff-dev  libtinyxml-dev  libtool  libudev-dev  libusb-dev   libvorbis-dev  libxinerama-dev  libxml2-dev  libxmu-dev  libxrandr-dev  libxslt1-dev
  libxt-dev  libyajl-dev  lsb-release  nasm  python-dev  python-imaging  python-support  swig
  unzip  yasm  zip  zlib1g-dev libmp3lame-dev libfuse2 doxygen openjdk-7-jre-headless libsdl1.2-dev libsdl-image1.2-dev libltdl7 libavahi-compat-libdnssd1 libao4 locales
```

commands will change only slightly for armhfjessie - creating jessie env
```
debootstrap --no-check-gpg --arch armhf --foreign Jessie ./armhfjessie http://ftp.us.debian.org/debian
```
after packages are downloaded and command finishes, we have to finalise the install by unpacking and configuring all the packages. this is again handled automatically by debootstrap. just we need it to run in target arch environment via chroot.
```
cp /usr/bin/qemu-arm-static ./armhjessie
chroot ./armhfjessie debootstrap/debootstrap --second-stage
```
this goes to sources.list
```
deb http://ftp.us.debian.org/debian jessie main
```
```
wget http://xbian.brantje.com/pool/stable/main/x/xbian-package-repo/xbian-package-repo_1.0.0_armhf.deb
dpkg -i xbian-package-repo_1.0.0_armhf.deb
rm xbian-package-repo_1.0.0_armhf.deb
apt-get update
apt-get install xbian-package-cec-6q xbian-package-libtag xbian-package-shairplay-6q libafpclient-dev firmware-imx libimx libfslvpuwrap autoconf  automake  autopoint  autoconf  automake  autopoint  autotools-dev  cmake  curl
debhelper default-jre gawk gperf libao-dev libasound2-dev libass-dev   libavahi-client-dev  libavahi-common-dev  libavcodec-dev  libavfilter-dev  libavformat-dev  libavutil-dev  libbluetooth-dev  libbluray-dev  libboost-dev  libboost-thread-dev  libbz2-dev  libcap-dev  libcdio-dev libgpg-error-dev
    libcurl4-gnutls-dev   libcwiid-dev  libdbus-1-dev  libenca-dev  libflac-dev  libfontconfig-dev  libfreetype6-dev  libfribidi-dev    libiso9660-dev  libjasper-dev  libjpeg-dev  libltdl-dev  liblzo2-dev
  libmad0-dev  liblockdev1-dev libmicrohttpd-dev  libmodplug-dev  libmpcdec-dev  libmpeg2-4-dev  libmysqlclient-dev  libnfs-dev  libogg-dev  libpcre3-dev  libplist-dev  libpng12-dev   libpng-dev  libpostproc-dev  libpulse-dev  librtmp-dev  libsamplerate-dev libafpclient-devv  libsmbclient-dev  libsqlite3-dev  libssh-dev  libssl-dev  libswscale-dev  libtiff-dev  libtinyxml-dev  libtool  libudev-dev  libusb-dev   libvorbis-dev  libxinerama-dev  libxml2-dev  libxmu-dev  libxrandr-dev  libxslt1-dev
  libxt-dev  libyajl-dev  lsb-release  nasm  python-dev  python-imaging  python-support  swig
  unzip  yasm  zip  zlib1g-dev libmp3lame-dev libfuse2 doxygen openjdk-7-jre-headless libsdl1.2-dev libsdl-image1.2-dev libltdl7 libavahi-compat-libdnssd1 libao4 locales
```

depending on what our interest is in regards to target system, we don't need to deploy both buildsystems. for RPI just armhfwheezy is enough. 

last step is to make armhfwheezy and armhfjessie we created visible for schroot. this is done by editing /etc/schroot/schroot.conf and adding those sections:
```
[armhfjessie]
type=directory
users=root
root-users=root
directory=/mnt/armhfjessie

[armhfwheezy]
type=directory
users=root
root-users=root
directory=/mnt/armhfwheezy
```

you can add any user (even not root) as needed and for sure change "directory=" to reflect actual directories you debootstrapped our buildroots into. for simple test we can now try:
```
schroot -c armhfwheezy (or armhfjessie)
```
if you get output like this and no error, all is fine
```
mk@debian:~$ schroot -c armhfjessie
(armhfjessie)mk@debian:~$ 
```

now we only have to clone the repos we are interested in. then just descent into package dir you want to build and run "./run.me". by default this would try to compile .deb packages for all supported architectures and configure branches. this can be limited by calling "./run.me --arch rpi". only for RPI will be prepared. 

**(each platform/branch target is configured as separate directory under ./build. it is containing related config files and that's also the directory where finally .deb file will be stored. each directory name as seen there is valid --arch PARAM)**

build scripts are able to utilise all available CPUs in the system for parallel building. to allow that, export MAKEFLAGS='-jX' where X the degree of parallel processes allowed. usually this is set to match number of CPUs so general approach would be for instance putting following line into ~/.profile
```
export MAKEFLAGS="-j$(grep -c processor /proc/cpuinfo )"
```

mk & anaconda 
2014