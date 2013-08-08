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
# 2. Compiling taglib (XBMC dependency)
# 3. Compiling libcec 
# 4. Compiling libshairport
# 5. Compiling XBMC
# 6. Compiling PVR Addons
# 7. Compiling xbmc-wiiremote

# 1. Cloning & setting up the buildfs

# Execute all steps as super user
  sudo su 

# Cloning and setting up the repo
