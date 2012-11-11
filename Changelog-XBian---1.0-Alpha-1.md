### XBian 0.8.3 – 20/10/2012

* You can now view the CPU temp of your pi (System -> System information -> Hardware) (Thanks to CurlyMo!)
* Fixed an issue with time/clock people were having on XBian 0.8.2
* Added a new version of XBMC (Note: XBMC is still in alpha!)
* Upgraded to libcec version 2.0.2
* Upgraded to a new firmware, this should fix turbo mode corrupting your SD card
* Initial support for the 512MB raspberry pi (autosplit for 512MB pi is 256/256)
 

XBian 0.8.2 – 13/10/2012

Added a new XBMC build which will fix a lot of bugs and improves performance
Added PVR (also included the PVR addons)
Full airplay support (Thanks to the XBMC team!)
Changed force_turbo=1 to force_turbo=0 in /boot/config.txt as this could void warranty when overclocking via raspi-config
Reverted to the official raspberry pi kernel (it’s safe to rpi-update 128 now)
Upgraded libcec to version 2.0.0 (Nice work Pusle-Eight!)
Enabled webserver by default
 

XBian 0.8 – 01/10/2012

New raspberry pi firmware
Improved analogue audio
Included R-win’s 3.2.7 kernel V3, see: http://xbian.org/forum/viewtopic.php?f=13&t=1354 (Great work R-win!)
Added colors to the console
Fixed ‘Unable to resolve host’ when executing the sudo command
Added FIQ patch
Added raspi-config (Thanks to CurlyMo!)
Added turbo mode (Very experimental! Can cause sd card corruption! Be warned! )
Added a parition resizer addon (All credits to R-win for creating this!)
New Memcpy/Memset this should make XBMC more fluent in some cases
Added usb automount support for exFat formatted devices
Fixed some typos in the XBian setting add-on (thanks to Fma965).
Added a script which allows you to set MPEG-2/VC-1 license key’s, available in the XBian settings addon.
Replaced the XBMC splash screen
Added libcec 1.9
Improved XBMC menu smoothness
 

XBian 0.6.3 – 27/08/2012

Fixes rootfs permission issues (thanks to XDrive and Hexagon!)
New 3.2.27 linux kernel (thanks to MrEngman for making a new script to work with this kernel!)
Fixed text from appearing behind videos/pictures. (thanks for Firesphere for the help!)
Shutdown and reboot in XBMC now working (thanks to ihipop!)
 

XBian 0.6.2 – 18/08/2012

HDMI Force hotplug option availbe in the XBian addon settings, this forces HDMI output so your tv doesn’t have to be turned on. (thanks to Hexagon for the tip)
Added a new xbmc build (still 12 alpha 5 though)
Replaced rpi-cecd with Pulse-Eight libCEC (Thanks to opdenkamp for the help)
Added the unzip.deb again because it was missing in XBian0.6 (no internet required with MrEngman’s script anymore).
Cleaned the fresh image a little bit because it was containing test data (thanks to XDrive and Hexagon for the tips!)
 

XBian 0.6.1 – 15/08/2012

Fixed some USB issues
Updated splash logo (thanks to Draven68!)
Fixed a typo in the XBian settings addon
Updated the hostname from raspberry-pi to XBian TESTED
Increased playback performance (thanks to dikonist!)
Reduced ram usage
RTL8188CUS WiFi setup is enabled again (thanks to MrEngman for the new driver!)
 

XBian 0.6 – 13/08/2012

Updated the  XBian Settings addon to be more user friendly
Very big performance improvements (switched to the stock kernel, this one is smaller and is faster)
Stability improvements (it shouldn’t crash now anymore regardless what you do!)
Image is smaller
Reduced RAM usage.
Updated overclock settings to arm_freq=840 , core_freq=375 (a lot of users are reporting this is a (almost) perfect clock!).
XBian 0.5 – 09/08/2012

Includes a new version of XBMC (12.0 alpha 5)
Wireless support (RTL8188CUS , big thanks to MrEngman for this!!)
Upgraded the logo (thanks to Chronoz!)
Updated cec (rpi-cecd), supports more remotes/tv’s now. (thanks to Hexagon)
Fixed an issue where xbmc showed a black screen when playing a movie. (thanks to rikardo1979)
XBian 0.4.2 – 06/08/2012

Changed overclock to arm_freq=800 and core_freq=450, this should work on almost all raspberry pi’s
Cleaned up the rootfs (this maybe resolve an issue that stopped XBian from booting the second time)
Added experimental lirc support
Added samba package
Increased swap to 500 mb (this maybe resolve an issue where XBian froze)
 

XBian 0.4.1 – 04/08/2012

Fixed the networking issue people had with XBian 0.4
Updated the XBian Settings addon slightly to be more user friendly
 

XBian 0.4 – 03/08/2012

Added XBian Setttings addon (see http://forum.xbian.org/viewtopic.php?f=7&t=10 on how to use, currently it can only set the 5 sec time out at startup)
NFS should be working out of the box now, please report back if it works! (thanks to norp!)
Fixed an issue where it would take verry long to startup when no ethernet cable is connected
 

XBian 0.3 – 02/08/2012

Reduced overclock settings to arm_freq=800 core_freq=350 because some pi’s couldnt handle arm_freq=850, core_freq=450. NOTE: If your pi doesn’t play 1080p 5.1dts smoothly try adjusting these values (e.g. arm_freq=900/800 , core_freq=450).
 Added disable_overscan=1 to the config.txt
 Removed some unnecesary startup scripts
 Slightly better performance (thanks to fraz0815 for the tip!)
 Fixed a rare issue where command line text was showing behind a movie (thanks to masterluke!)
 Changed some scrapers (because some were broken)
 New kernel (3.2.21)
 Experimental CEC support (thanks to norp!)


XBian 0.2 – 01/08/2012

Reduced the size of the image even more! (+/- 1.5gb with 400MB free space)
Added Airplay support (note: not all functions are working, see XBMC – AirPlay)
Added NFS support
Includes a newer version of XBMC (28/07/2012 12.0 Alpha4)
Added AFP support
Lower overclock settings so it will work on more raspberry pi’s (arm_freq=850,core_freq=450)
Replaced the default XBMC splash screen with the XBian logo
 

XBian 0.1.1 – 31/07/2012

Reduced the size of the image slightly so it will fit on all 2GB sd cards
 

XBian 0.1 – 29/07/2012

Initial release
