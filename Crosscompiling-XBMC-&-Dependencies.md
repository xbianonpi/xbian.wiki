```
#
#Copyright 2012 Koen Kanters, Raspbian
#This file is part of XBian - XBMC on the Raspberry Pi.
#
#XBian is free software: you can redistribute it and/or modify it under the 
#terms of the GNU General Public License as published by the Free Software 
#Foundation, either version 3 of the License, or (at your option) any later 
#version.
#
#XBian is distributed in the hope that it will be useful, but WITHOUT ANY 
#WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS 
#FOR A PARTICULAR PURPOSE. See the GNU General Public License for more 
#details.
#
#You should have received a copy of the GNU General Public License along 
#with XBian. If not, see <http://www.gnu.org/licenses/>
#

# For this guide we used Debian Wheezy 64-bit, other distributions should also work but are not tested

# Chapters
# 1. Cloning & setting up the buildfs
# 2. Compiling XBMC
# More to come!

# 1. Cloning & setting up the buildfs

  # Execute all steps as super user
  sudo su 

  # Cloning and setting up the repo
  cd /opt
  wget https://downloads.sourceforge.net/project/xbian/development/buildfs.tar.gz?r=&ts=1378574307&use_mirror=freefr -O buildfs.tar.gz
  cp /etc/network/interfaces /opt/buildfs/etc/network/interfaces
  cp /etc/resolv.conf /opt/buildfs/etc/resolv.conf
  mount proc -t proc /opt/buildfs/proc
  chroot /opt/buildfs


# 2. Compiling XBMC
  cd /opt
  
  # If you want to compile XBMC Gotham replace "Frodo" with "Master"
  git clone --depth 5 -b Frodo https://github.com/xbmc/xbmc xbmc
  cd xbmc

  # Patching XBMC
  wget https://raw.github.com/xbianonpi/xbian-patches/buildfs/xbmc/patch-XBMC.sh
  chmod +x patch-XBMC.sh

  # If you want to compile XBMC Gotham replace "12" with "13"
  sh patch-XBMC.sh 12

  # Building XBMC
  sh tools/rbp/setup-sdk.sh
  make -C tools/rbp/depends/xbmc
  make # U can use "Make -j" to compile multiprocessor
  
  # Preparing XBMC binaries
  mkdir /opt/xbmc-bin
  make DESTDIR="/opt/xbmc-bin" install 

  # The XBMC binaries can now be found in /opt/xbmc-bin, you can copy these over to your Raspberry Pi
```