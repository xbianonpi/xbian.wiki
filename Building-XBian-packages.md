Basically XBian is set of packages/applications/tools, to user delivered in the form of installable .deb packages and installable on top of Debian-based linux distribution. Currently tested distros are Raspbian/Wheezy running as default system on RaspberryPI, Debian/Wheezy and Debian/Jessie running as base system on Cubox-i devicess (Solo, Duo, Quad core including HummingBoard). 

For XBian that means two build platforms. Because armv6 (RPI) and armv7 (IMX6) are binary compatible, it is not needed to build each binary twice. It is needed only in case the target systems use different libraries so the binary would be linked wrong.

All XBian's packages have own repository all found on github and owned by *xbianonpi* user. Each repository contains all necessary information/sources/patches/scripts/and workflow to allow easy building and deployment. All packages follow same structure and all can be processed automatically by XBian's build scripts located at xbianonpi/xbian. Practically there are needed just three steps for anyone to be able to participate in development and/or just prepare binary for local use or even prepare .deb packages and distribute them for installations. 

1) we need a build system - any Linux (current arch is not important - it can be x86_64, Sparc, ..., even arm). only requirement is to have internet connection, installed git and available packages to install qemu-static and buildingtools. 
2) we need environment we build into - currently Wheezy like and Jessie like.
3) just git clone xbian-repo-address 
4) start the auto build & delivery workflow represented by build.package script and gen.package script

the behaviour of the scripts can be set in many ways through config files which are part of build package (nit the scripts), but by default they come preconfigured for following actions:
       a) original sources are cloned locally
       b) XBian patches and changes are applied
       c) sources are preconfigured & configured with XBian's settigs
       d) sources are build
       e) binaries are 'installed' into package template dir
       f) package is build and compressed into single .deb file 

We can prepare Wheezy & Jessie environments with help of debootstrap tool available for Debian and Ubuntu systems. 
```
apt-get install debootstrap qemu-user-static
```
then creating Wheezy env
```
debootstrap --arch armhf --foreign Wheezy ./armhfwheezy http://mirrordirector.raspbian.org/raspbian/
```
after packages are downloaded and command finishes, we have to finalise the install by unpacking and configuring all the packages. this is again handled automatically by debootstrap. just we need it to run in target arch environment via chroot.
```
cp /usr/bin/qemu-arm-static ./armhfwheezy
chroot ./armhfwheezy debootstrap/debootstrap --second-stage
```
this will install ~150-200mb of packages. we just need few more packages to install to be able later to compile any of XBian's packages. this we will install from upstream repositories and from XBian repository. 

```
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
