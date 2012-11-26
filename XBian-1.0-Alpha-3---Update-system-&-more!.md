Hi all,

We are proud to announce XBian 1.0 Alpha 3. This release contains some minor bug fixes but a major improvement: APT based packaging and update system. 

## XBian apt repository
We've set up our own apt repository. This enables us to update the system with apt-get upgrade. However, a cool new feature is that you don't have to wait until a new update is released to update individual XBian packages. We shall release new versions of the kernel, XBMC, Lirc and xbian-config seperately from the XBian updates. When you install the final update, XBian will know what version of a certain program you're running so you don't have to reinstall it again. The final update will then only contain some minor patches to core system files. However, it could happen that we have to hold some packages back because of some work in progress from our side. But most of the time you can just update the packages in between official releases. This simply means updating XBian / XBian related packages is as easy as running : sudo apt-get upgrade.

## XBMC 12b1 - Frodo 
As some of you already know, XBMC 12b1 - Frodo is released. We have included this version of XBMC in this version of XBian. This will fix some XBMC related bugs. The full changelog of XBMC 12b1 - Frodo is available here: http://xbmc.org/natethomas/2012/11/15/xbmc-12-0-frodo-beta-1/

## How to update from XBian 1.0 Alpha 2 to XBian 1.0 Alpha 3
Because we first need to setup the apt repo’s we have to run a bash script first. This however, will be the last time we are going to use these kinds of bash scripts (you all knew from our previous XBian versions) to update. Updating in subsequent releases will be handled by xbian-config and apt.

To update from XBian 1.0 Alpha 2 to XBian 1.0 Alpha follow this steps.
  1. SSH into XBian (user: xbian    pass:raspberry)
  2. Execute these commands:
```
	sudo su
	wget http://jb.xenserver.sk/xbian/update.sh
	perl -p -i -e "s/\r\n/\n/g" update.sh
	chmod +x update.sh
	./update.sh
```
  3. Now wait  a few minutes, after a reboot XBian 1.0 Alpha 3 is installed on your pi! 

The full XBian 1.0 Alpha 3 changelog is available here: https://github.com/Koenkk/xbian/wiki/Changelog-XBian-1.0-Alpha-3

## Website down-time
You may already noticed that our website has some downtime for about a week now. This is due to 24/7 DDOS attack’s on our server. We are working hard to restore full service any time soon. 

## Need support?
If you have any questions feel free to contact us on twitter (@xbianonpi or @koenkk), facebook: https://www.facebook.com/XBianOnPi?ref=ts&fref=ts, IRC (http://webchat.freenode.net/?channels=xbian) or forum http://xbian.org/forum/. If you have any issues, feel free to report them here: https://github.com/Koenkk/xbian/issues?state=open or on our forum: http://xbian.org/forum/viewtopic.php?f=40&t=1797
 
## Fresh image
You can download a fresh image from here: http://jb.xenserver.sk/xbian/XBian1.0Alpha3.img