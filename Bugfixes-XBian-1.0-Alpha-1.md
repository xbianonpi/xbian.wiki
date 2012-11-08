#Bugfixes for XBian 1.0 Alpha 1
======================================================
#Issue #8 Remotes + #36 (Logitech) keyboard not working
In general this fixes the problem for most people:
```
sudo usermod -a -G input xbian && sudo sed -i '$d' /etc/rc.local
sudo echo -e "chmod 0666 /dev/tty0\nexit 0" >> /etc/rc.local
reboot
```
Users with the logitech K400 keyboard need an additional fix. People say it's due to the 3.2.27 kernel and should be fixed in 3.6.x (unconfirmed).
```
sudo sed -i '$d' /etc/rc.local
sudo echo -e "modprobe -r hid_logitech_dj\nmodprobe hid_logitech_dj\nexit 0" >> /etc/rc.local
reboot
```
##Issue #23 Movies/TvShows not being added to Libraries
Fixed by updating to a newer XBMC buid.
### Stopping XBMC and making a backup of the current XBMC
```
sudo /etc/init.d/xbmc stop
sudo mv /usr/local/lib/xbmc /usr/local/lib/xbmc.bak
```
###Cloning XBian GitHub
```
sudo rm -rf /home/xbian/source
cd /home/xbian/
git clone --depth 5 https://github.com/Koenkk/xbian.git source
cd source
```
###Installing the new XBMC build
```
sudo cp -R usr/local/lib/xbmc /usr/local/lib
sudo cp -R usr/local/share/xbmc /usr/local/share
sudo chmod +x /usr/local/lib/xbmc/xbmc.bin
```
###Starting the new XBMC build
```
sudo /etc/init.d/xbmc start
```
### If you want to restore to the old XBMC build execute the following commands
```
sudo /etc/init.d/xbmc stop
sudo rm -rf /usr/local/lib/xbmc
sudo mv /usr/local/lib/xbmc.bak /usr/local/lib/xbmc
sudo /etc/init.d/xbmc start
```
##Issue #27 Unable to add a library source by NFS
_Replace x.x.x.x with you're server ip_
###Solution 1
```
nano /home/xbian/.xbmc/userdata/sources.xml
```
Then add a new source for e.g. video:
```
<sources>
    <programs>
        <default pathversion="1"></default>
    </programs>
    <video>
        <default pathversion="1"></default>
        <source>
            <name>Movies</name>
            <path pathversion="1">nfs://x.x.x.x/video</path>
        </source>
    </video>
</sources>
```
###Solution 2
Mount you're NFS share as a filesystem directory
```
sudo mkdir /media/video
sudo mount -t nfs x.x.x.x:/video     /media/video
```
For automounting at boot add this to you're /etc/fstab
```
x.x.x.x:/video     /media/video    nfs     defaults 0 0
```
Now add /media/video as a source in XBMC
###Solution 3
Try adding the NFS Share manually by adding it via 
```
[Add source] --> [Add network location]
```
Enter the IP of you're NFS server and set the type to NFS. 
The working configuration in /etc/exports (on a ubuntu 12.10 server):
```
/home *(rw,sync,fsid=0,crossmnt,insecure)
```
With these settings the share should also be available under:
```
[Add source] --> [NFS]
```
##Issue #37 Airplay/Zeroconf is not working
```
sudo apt-get install avahi-daemon
```