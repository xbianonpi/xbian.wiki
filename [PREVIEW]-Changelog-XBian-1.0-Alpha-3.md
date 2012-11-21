#XBian 1.0 Alpha 3 Changelog
==================================
XBian 1.0 Alpha 3 contains some new important and
long waited for features. We've set-up a custom
apt repository for installing updates and packages.
Updating XBian is now as easy as updating debian
packages. Just run apt-get upgrade. We've also added
the first beta of XBMC v12 - Frodo. So, XBMC will be a
lot more stable in Alpha 3. 

##Bugfixes
==================================
- xbian-config: No reboot after network change (issue #63)
- Fixed an issue where XBMC couldn't access the USB attached drive (issue #70)
- Fixed black terminal when exiting XBMC (issue #72)
- xbian-config: Static network configuration does not work (issue #93)

##Improvements
==================================
- Start xbian-config when closing XBMC (issue #38)
- XBMC Frodo Beta 1, this solves a lot of XBMC bugs and increases performance (issue #74, #75)
- Advancedsettings.xml is now XBMC Frodo proof (issue #88)
- Added the MythTV PVR add-on (issue #92)
- New XBian apt repository 
- Added LIRC srm7500libusb support
- Added ASS subtitle support (issue #91)
- After hours of testing, the network settings all work now.
- The memory split has been improved (issue #84)

##xbian-config additions
==================================
- Removed dependency of LUA (issue #57, #34, #55, #62)
- Fixed network settings (issue #93, #58)
- New section for managing installed services (issue #73)
- Fixed button labels for Root enabled SSH
- Add/remove packages + updates through apt repository (issue #66, 

##Special thanks to
==============================
Firesphere